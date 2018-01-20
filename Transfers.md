To communicate with USB devices, device drivers send and receive their data in the form of transfers.
A transfer is a term used between xHC and the xHC driver. A single transfer can wrap multiple USB packets.
The software leaves the division of the transfer into packets to xHC. Each transfer is sent using an USB endpoint of the matching type, which must be set up before the communication.

# Transfer rings
Each transfer regardless of its type uses a transfer ring. A transfer ring is a data structure consisting of **Transfer Request Blocks (TRB)** stored consecutively in the memory.
Each TRB points to only one continuous data buffer in the memory.
Multiple TRBs can be chained together to form a **Transfer descriptor (TD)** to create transfers for larger data.

# Control transfers
Control transfers are the type of transfers used for device initialization and sending the device commands. For example, a driver wishing to read a device descriptor executes a control transfer, decides to send another control transfer to setup a specific USB interface.
A single control endpoint 0 is automatically configures during the device setup.

## Control transfer structure
Each control transfer must consist of at least 2 TRBs. These directly correspond to USB control transfers stages.

The first TRB is always a *Setup stage TRB*, which describes the device request. This TRB doesn't point to a data buffer, the 8 bytes of setup data is stored instead of the buffer address.

After the setup packet, there may be one, or more chained *Data stage TRBs*. These enclose the data sent with the control transfer. If there is no data, these are skipped.

At last, the *Status stage TRB* is chained to the previous ones. This is used to report the status of the request.

# Bulk transfers
When the device needs to send bursts of large data, such as mass storage, or sending data to a printer, it uses bulk transfers. Bulk endpoints provide a best effort service. Executing a bulk transfer is as simple as setting up a TD and adding it to the transfer ring.

## Bulk streams
USB 3 specification also defines an abstraction over bulk transfers in a form of streams. Multiple streams share the same bulk endpoint. A device driver sets up the stream the transfer belongs to and it is upon a device to switch to the correct stream to send or receive the data. A device and its device driver may the use streams to bypass the limitations of USB endpoints (maximum of 31 endpoints) by declaring up to 65533 streams over a single endpoint. An example of a device using streams is a mass storage device, which allows using a single stream for every SCSI tag.

On the xHC driver side, every stream has its own transfer ring, which it uses to schedule TDs. The active streams are then maintained by xHC and communicated to the physical device.

Our driver provides an implementation of streams for XHCI. During the development of this support, we didn't encounter any real device supporting streams and therefore our stream support is completely untested and its API is not yet exposed to device drivers.

Streams are setup by calling `xhci_endpoint_request_primary_streams()` or `xhci_endpoint_request_secondary_streams()`. The first function creates a linear array of stream structures, which may run into memory problems if the requested amount of streams is too large, as this requires a large continuous memory buffer. This problem can be solved by using the second function to setup two-level stream structures, although these may not be supported by every host controller. The streams may be removed again by calling `xhci_endpoint_remove_streams()`. It is the device driver's responsibility to ensure that no transfers are scheduled when it is calling these functions.

# Interrupt transfers
Interrupt transfers are used by the device drivers to ensure transfers with required low latency. These transfers are used by HID devices.

When an interrupt endpoint is setup, the xHC calculates required bandwidth to fulfill the endpoint requirements and reserves the bandwidth for the endpoint. This ensures the required latency is met as the reserved bandwidth is never offered to other endpoints.

Scheduling an interrupt transfer isn't different from a bulk transfer. It consists of setting up a TD and adding it to the transfer ring.

# Isochronous transfers
Isochronous transfers are the most complicated transfers. They guarantee a constant interval at which the device may send or receive a set amount data. The bandwidth for this data is again reserved during the endpoint initialization.

Unlike with interrupt transfers, there is no attempt at error correction, or retrying failed or refused transfers. The focus is put on consistent transmission of data. The examples of devices using isochronous transfers are audio and video devices, such as speakers, or video cameras.

## Scheduling isochronous transfers
Every isochronous transfer has strictly defined maximum size and the time of its schedule. The xHC driver is responsible for putting the TD at most 895 milliseconds and at least few microframes *(1 microframe = 125 μs, the amount of microframes is HC specific)* before it is processed. If the transfer's size exceeds the maximum allowed size, the transfer is refused by the xHC.

## Differences in semantics
Because of the properties of isochronous transfers, we had to implement isochronous transfers differently than the rest of transfer types.

The first notable difference is the hard deadline of scheduling a single transfer. Because of that, we had to avoid a synchronous API to meet the deadlines in time. In case of OUT transfers *(host to device)*, the device driver is allowed to schedule few transfers in advance so that there is a small amount of transfers buffered to schedule. In case of IN transfers, we use the inverse approach. We schedule the IN transfers of maximum size allowed on the ring and read the data from the device in advance. The device driver then just withdraws already read data. The size of our buffer of transfers depends on the interval of the isochronous endpoint to prevent buffering data too much in advance and therefore transmitting old data.

The second difference follows from the first one. Since the buffers can have no data ready when the read is called *(for IN endpoints)*, there are 2 possibilities to react to this situation. Either we could send an error code back to the device driver so it can retry it later, or we could sleep the request until the data arrives. We have decided to take the second approach as it doesn't generate excessive IPC calls. According to the *Async framework* documentation, IPC sessions should be synchronous and therefore waiting in the fibril inside the xHC driver would lock the entire IPC communication for all other endpoints. In reality, the current implementation uses another parallel session for every request. If this is ever changed or fixed, isochronous sessions will require to clone a session and use their own custom session.

## Detecting overrun and underrun
Isochronous endpoints are scheduled by the xHC when the doorbell is first rung, which our driver does after a first batch of transfers is scheduled. Since then, the xHC processes one TD every interval. If there is no TD available on the ring, this is an error for the xHC, which removes the endpoint from its schedule and generates a *Ring overrun* or *Ring underrun* event. When these events are detected, we reset our buffers and let the driver to restart the transfers.

Unfortunately, some host controllers (at least the one that QEMU emulates) don't generate these events. We circumvent this by ringing the doorbell every time we schedule a transfer on the ring. On top of that, we have a timer running, which is reset every time we receive a transfer event. If the timer runs out, we interpret this as a ring error and do the same procedure as with ring overrun/underrun errors.
