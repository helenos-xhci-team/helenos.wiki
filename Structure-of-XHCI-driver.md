This page explains, what you can find in the `uspace/drv/bus/usb/xhci` directory, and the rationale behind spliting it this way.

<dl>
<dt>main.c</dt>
<dd>Initialization as a DDF driver, using libusbhost. Contains adaptors for libusbhost to inner event handlers.</dd>
<dt>hc.h, hc.c</dt>
<dd>Main implementation of HC driver. Contains generic code such as HC initialization, IRQ handling, scheduling. In general, contains code that did'nt fit anywhere more specific.</dd>
<dt>bus.h, bus.c</dt>
<dd>Implementation of [[bus operations|Refactoring-of-libusbhost]]. Contains code to handle device add (enumeration) or removal.</dd>
<dt>commands.h, commands.c</dt>
<dd>xHCI defines both direct register writing and commands written on a ring for communication with the host. These files create a thin abstraction for placing commands on the command ring and accessing the result.</dd>
<dt>endpoint.h, endpoint.c</dt>
<dd>Code related to setting up and tearing down endpoints.
<dt>rh.h, rh.c</dt>
<dd>Roothub operation. XHCI, on contrary to older HC drivers, does not use a virtual roothub. Roothub in XHCI simply requires special handling.</dd>
<dt>scratchpad.h, scratchpad.c</dt>
<dd>Allocation and deallocation of scratchpad buffers.</dd>
<dt>streams.h, streams.c</dt>
<dd>Setup of bulk stream contexts.</dd>
<dt>transfers.h, transfers.c</dt>
<dd>Scheduling of transfers and specifics of different transfer types.</dd>
<dt>trb_ring.h, trb_ring.c</dt>
<dd>Data structures and operation functions for handling TRB rings, as a common structure for exchanging information with the controller.</dd>
<dt>debug.h</dt>
<dd>Various debug functions to dump data structures and convert constants to strings.</dd>
<dt>hw_struct/common.h</dt>
<dd>Common functions for communication with controller. Files in this directory shall reflect what host controllers expect from the driver, and as such they shall be append-only.
</dd>
<dt>hw_struct/regs.h, test/reg-ops.c</dt>
<dd>Utility macros to access registers both conveniently and safely. Registers are defined in a declarative way using macros, and can be then accessed without knowing what is their precise location. The header file then contains definitions of all registers in the register interface of XHCI.<dd>
<dt>hw_struct/context.h</dt>
<dd>Data structures and access macros of structures shared between host and controller, usually referred to as various contexts.
<dt>hw_struct/trb.h</dt>
<dd>Definition of TRB structure and constants, access macros for TRBs.
<dt>Makefile, xhci.ma</dt>
<dd>Driver boilerplate.</dd>
</dl>