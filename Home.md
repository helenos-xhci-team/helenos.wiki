The HelUSB3 project is a _Software project_ at the Faculty of Mathematics and Physics, Charles University in Prague. Our goal was to extend the implementation of HelenOS with the following features (taken from the project assignment):

* [[Implement driver for xHCI USB host controllers|Structure-of-XHCI-driver]]
   * Support for transfer speeds according to USB 1.0, 1.1, 2.0 and 3.0
   * Enumerating devices on USB 3.0 and passing them to the Device Driver Framework (to run the device drivers)
   * Retaining compatibility with already implemented HCs (OHCI, UHCI, EHCI)
   * Retaining device driver independence on the HC implementation
   * Tested in QEMU and with NEC Renesas uPD720200
* [[Implement USB device disconnect (both expected and unexpected)|Device-Disconnect]]
* [[Implement isochronous transfer mode|Isochronous]]
* Optionally subset of following:
   * USB Power management
   * Test with more HCs: Intel Sunrise Point-H, controllers present in kits/SoCs like BeagleBoard, BeagleBone, Raspberry Pi
   * [[Implement new USB device drivers|Things-we-did-that-do-not-deserve-a-page-on-their-own#usb-tablet]]
   * [[Finish USB bandwidth management (stubs in USB 2.0 speeds)|Things-we-did-that-do-not-deserve-a-page-on-their-own#usb-2-bandwidth-accounting]]
   * Debug drivers on another platforms
* Refactor related code to better suit our needs


This wiki shall serve as a documentation-in-development.