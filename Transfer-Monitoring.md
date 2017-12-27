To demonstrate and benchmark performance of the XHCI stack, a proprietary subsystem has been implemented in HelenOS. The primary function of this subsystem is to communicate with a custom QEMU USB device over arbitrary endpoints and provide statistical information related to the communication. This way, it can be used to verify the correctness of message transmission, experiment with synchronization and to measure performance indicators.

In addition, since the subsystem is built on top of the USB device driver framework and has no XHCI-specific requirements, it can be also used to compare parameters of the XHCI stack with its predecessors.

The subsystem is composed of three parts:

<dl>
<dt>QEMU fork with a proprietary diagnostic device (usb-tmon)</dt>
<dd>This implementation of QEMU contains a virtual USB device, which carries the diagnostic device class descriptor.</dd>
<dt>USB Diagnostic Device Driver (usbdiag)</dt>
<dd>The usbdiag driver matches with the QEMU diagnostic device and facilitates all communication with it. It also exposes a remote interface for all HelenOS aplications.</dd>
<dt>User Frontend Program (tmon)</dt>
<dd>The tmon program is the primary user frontend in shell. It can use the interface exposed by usbdiag to perform various tests with diagnostic devices and return human-readable results.</dd>
</dl>

# QEMU Device
> TODO @Dzejrou

# Driver
> TODO @petrmanek

# Frontend
## Structure
This section explains what you can find in the `uspace/app/tmon` directory.

<dl>
<dt>main.c</dt>
<dd></dd>
<dt>resolve.h, resolve.c</dt>
<dd></dd>
<dt>tf.h, tf.c</dt>
<dd></dd>
<dt>burst_tests.c</dt>
<dd></dd>
<dt>list.c</dt>
<dd></dd>
<dt>commands.h</dt>
<dd></dd>
</dl>

## Usage
TODO