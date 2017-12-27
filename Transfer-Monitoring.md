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
<dd>Main entry point, command selection and usage string.</dd>
<dt>commands.h</dt>
<dd>Executable commands.</dd>
<dt>list.c</dt>
<dd>Implementation of the `list` command.</dd>
<dt>tf.h, tf.c</dt>
<dd>Testing framework, common code for all `test-*` commands.</dd>
<dt>resolve.h, resolve.c</dt>
<dd>Resolving DDF device from string using devman's IPC interface.</dd>
<dt>burst_tests.c</dt>
<dd>Implementation of burst tests.</dd>
</dl>

## Usage

```
tmon: benchmark USB diagnostic device

Usage: tmon command [device] [options]

      list - Print a list of connected diagnostic devices.
      test-intr-in - Read from interrupt endpoint as fast as possible.
      test-intr-out - Write to interrupt endpoint as fast as possible.
      test-bulk-in - Read from bulk endpoint as fast as possible.
      test-bulk-out - Write to bulk endpoint as fast as possible.
      test-isoch-in - Read from isochronous endpoint as fast as possible.
      test-isoch-out - Write to isochronous endpoint as fast as possible.

      -n --cycles
            Set the number of read/write cycles.
      -s --size
            Set the data size transferred in a single cycle.

If no device is specified, the first device is used provided that it is the only one connected. Otherwise, the command fails.
```