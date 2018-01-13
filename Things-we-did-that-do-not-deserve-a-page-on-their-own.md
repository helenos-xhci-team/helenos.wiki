## USB tablet

We extended the USB HID driver to accept absolute coordinates. That means you can use a USB tablet device.
The most useful it is when you run HelenOS in QEMU - then the mouse does not lock in the HelenOS window.

## USB 2 bandwidth accounting

As the heading says. We implemented bandwidth accounting for EHCI, based on the Bus Transaction Time described in USB 2.0 spec, chapter 5.11.3.