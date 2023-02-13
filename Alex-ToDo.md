# Rust Book


# QEMU/Unicorn
Also, on the side, try to run a VM using the qemu-system-XXX command line where XXX is the target, to understand what QEMU system is (qemu-user is useless to us now). Also, try Unicorn emulator. U don't need to build it urself, I believe the Python bindings will download/build the DLL and just use it. Haven't used it myself but I believe it's automated. 
Try to understand the example in there. 
What I'm trying to achieve is a competitor to Unicorn/libcpu, that is what DaggerBytes is. 
We can add also a tool (or sometimes called a runtime) for it, that is a QEMU competitor.


# MMIO Emulation (First PR)
Basically a byte array, with get/set/...etc. functions

But it won't be just that, we need to be able to restrict regions of memory so that if a write happens on those regions, we call the requested callback (e.g. a callback that would clear the JIT cache if someone modifies a matching code in memory, and next time the CPU tries to execute the code it would have recompile it again).


We first design and develop a memory API, or also known as MMIO


MMIO interface:
    - In-memory MMIO (most common use), and probably fastest.
    - In-memory + swap file (use storage for extra RAM size).
    - Use DB as RAM 🤣. Terrible performance.
    - Use network drive as RAM 🤡.
    - The possibilities are limitless, but also hilarious.
Anyways, u get the idea, it's gonna be some storage of bytes array, with get/set/...etc.

That's the interface, or speaking in Rust language, a Trait.

# Testing (Second PR)
Test out every method we write here
Cargo test for unit tests


# Architecture Instruction Set Implementation (Third PR)
Then, we start studying a target we want to implement, study the most common instructions, say we read X86 (or if u want to go above and beyond, study X64 - we will go there eventually).




