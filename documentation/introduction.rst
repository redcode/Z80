============
Introduction
============

The Z80 library implements a fast, small and accurate `emulator <https://en.wikipedia.org/wiki/Emulator>`_ of the `Zilog Z80 <https://en.wikipedia.org/wiki/Zilog_Z80>`_. It emulates all that is known to date about this CPU, including the undocumented behaviors, `MEMPTR <https://zxpress.ru/zxnet/zxnet.pc/5909>`_, `Q <https://worldofspectrum.org/forums/discussion/41704>`_ and the `special RESET <http://www.primrosebank.net/computers/z80/z80_special_reset.htm>`_. It also has the honor of having been the first open-source project to provide full emulation of the interrupt mode 0.

Limitations
===========

Granularity
-----------

Fetch/execute overlapping
-------------------------

Real Z80 CPUs overlap some operations of certain instructions with the fetch phase of the next instruction or interrupt response. For example, the effective modification of registers A and F. The library does not emulate this feature for speed reasons and only guarantees register coherence at the instruction level, not at the T-state level.

Normal RESET
------------

BUSREQ
------

Optional features
=================

There are several optional features in the Z80 library that can be enabled or disabled at compile time to adjust the emulator to the needs of your project. The following subsections describe each of these features and provide recommendations for package maintainers regarding whether or not to enable them when generating distribution packages of the shared library.

:c:func:`z80_execute`
---------------------

This function performs a partial emulation of the Z80 CPU that ignores interrupts and the special RESET. It is somewhat faster than :c:func:`z80_run`, since the emulation loop does not have to check each iteration for pending interrupts before executing the instruction.

Not enabling the implementation of this function allows a slight reduction in the size of the library, but it is usually marginal.

Package maintainers should enable the implementation of the :c:func:`z80_execute` function.

Fast R
------

The Z80 CPU increments the R register after each M1 cycle without altering its most significant bit, commonly known as R7, which is only modified by the ``ld r, a`` instruction. The library keeps the refresh counter in the seven least significant bits of :c:data:`Z80::r<Z80.r>` and the value of R7 in :c:data:`Z80::r7<Z80.r7>`; the :c:func:`z80_r` function combines both to return the complete value of R.

By default, :c:func:`z80_execute` and :c:func:`z80_run` copy R into :c:data:`Z80::r7<Z80.r7>` on entry and recompose the full value of R on exit, so that :c:data:`Z80::r<Z80.r>` is correct between calls. This copy and restoration is performed on every call, and is only noticeable for programs that call these functions frequently with a small number of cycles — for example, ``z80_run(cpu, 1)``.

Enabling this feature skips the copy and restoration of R7. On return, :c:data:`Z80::r<Z80.r>` contains only the 7-bit refresh counter, and R7 must be read from :c:data:`Z80::r7<Z80.r7>` through :c:func:`z80_r`. R7 is still emulated; only the completeness of :c:data:`Z80::r<Z80.r>` between calls is lost.

Package maintainers should **not enable** the Fast R feature, as :c:data:`Z80::r<Z80.r>` is part of the public interface and consumers may read it directly between calls. Applications that perform cycle-accurate emulation may enable it when compiling from source.

Interrupt mode 0
----------------

The maskable interrupt response in mode 0 executes an instruction supplied to the CPU via the data bus. Although most existing hardware only uses a few instructions from the control transfer groups, a real Z80 CPU can execute any instruction, even illegal ones, and also long sequences of ``DDh/FDh`` prefixes.

The Z80 library includes two different implementations of this interrupt mode: full, which emulates everything; and reduced, which emulates only the ``jp WORD``, ``call WORD`` and ``rst N`` instructions.

Enabling the full implementation of the interrupt mode 0 can increase the size of the library by 1 or 2 KiB approximately (depending on the target ISA and the executable format).

Package maintainers should enable the full implementation of the interrupt mode 0.

Notifications of ``reti`` and ``retn`` during the maskable interrupt response in mode 0
---------------------------------------------------------------------------------------

The Z80 emulator notifies the fetch of the instructions ``reti`` and ``retn`` through the callbacks :c:data:`Z80::reti<Z80.reti>` and :c:data:`Z80::retn<Z80.retn>`, respectively. This simplifies the emulation of chips such as the Zilog Z80 CTC, which monitors the appearance of the ``reti`` instruction on the data bus to evaluate whether the CPU is returning from an ISR.

It is presumed that the Z80 CTC is not capable of detecting ``reti`` when executed through interrupt mode 0. Furthermore, there is no known hardware that supplies these instructions to the CPU during the interrupt response. However, the notifications of ``reti`` and ``retn`` in the interrupt mode 0 have no impact on speed, the increase in the size of the library is minimal, and they can be disabled at runtime anyway.

Package maintainers should enable notifications of ``reti`` and ``retn`` in the interrupt mode 0, just in case.

Parity computation
------------------

Package maintainers should not enable parity computation.

Precomputed ``daa``
-------------------

Package maintainers should not enable precomputed precomputed ``daa``.

Q and QFF
---------

The undocumented flags XF and YF of the ``ccf`` and ``scf`` instructions depend on an internal state that reflects whether the previous instruction modified the flags. The library provides two abstractions of this state: Q, which models it as a copy of the F register, and QFF, which models it as a virtual flip-flop.

Q is the original implementation. Because it stores a copy of F, it cannot determine whether the previous instruction modified the flags when F is zero, and it forces the host CPU to wait for the new value of F before it can update both F and Q. QFF fixes both shortcomings: it records the information as a boolean, and setting it to 1 does not depend on F, so it should parallelize better. QFF is also required to emulate the behavior of the ST CMOS models. If both options are enabled, QFF takes precedence over Q.

Package maintainers should enable QFF.

Special RESET
-------------

The special RESET is a little-known pseudo-interrupt described in U.S. Patent No. `4,486,827 <https://zxe.io/depot/patents/US4486827.pdf>`_. It was first `documented <http://www.primrosebank.net/computers/z80/z80_special_reset.htm>`_ in detail by Tony Brewer. It is not of particular interest for the emulation of commercial systems, as no machine is known to make use of it except for a few development boards such as the Zilog In-Circuit Emulator (ICE).

Enabling the implementation of the special RESET is discouraged because it adds extra operations that slightly affect the speed of interrupt responses and the resumption of the HALT state.

Package maintainers should not enable the special RESET.

Unofficial ``reti`` opcodes
---------------------------

The ``retn`` instruction has 8 different opcodes: 1 documented, 6 undocumented and ``reti``, which is just the specific ``retn`` opcode whose execution is monitored by the Z80 CTC chip to know whether the CPU is returning from an ISR.

Some Z80 CPU emulators assign the 4 opcodes whose bit 3 is ``0`` to ``retn``, and the other 4 to ``reti``. However, as far as is known, the Z80 CTC and other similar circuits only monitor the execution of the two-byte instruction ``ED4Dh`` (i.e. the instruction that the official documentation designates as ``reti``).

Enabling unofficial ``reti`` opcodes will configure the instructions ``ED5Dh``, ``ED6Dh`` and ``ED7Dh`` as ``reti``, causing their execution to be notified through the :c:data:`Z80::reti<Z80.reti>` callback rather than :c:data:`Z80::retn<Z80.retn>`.

Package maintainers should never enable unofficial ``reti`` opcodes.

Zilog NMOS bug of the ``ld a,i`` and ``ld a,r`` instructions
------------------------------------------------------------

The Z80 CPU models that use NMOS technology have a bug that causes the P/V flag to be reset when a maskable interrupt is accepted during the execution of these instructions. This affects processors manufactured by Zilog, second sources, NEC and can also be found in CMOS models from SGS-Thomson (and possibly other companies).

Enabling the implementation of this bug adds code in the maskable interrupt response to check whether or not the previous instruction was ``ld a,i`` or ``ld a,r``, thus making the interrupt response slightly slower.

Package maintainers should, however, enable the implementation of this bug, as there is firmware and software that depend on it.
