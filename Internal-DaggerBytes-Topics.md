# Classes/Modules:
* Hardware Drivers (USB Redirection = filter USB messages and hijack it to be called by VM instead)
* Network Filter Drivers (Implement bridged network adapters, etc)
* Target/Host instruction sets

# Technical Problems:

What I'm trying to achieve is a high performance memory bounds check and also protect some parts of a memory buffer, so that if someone tries to modify it, it should panic and then I handle the panic and remove the JITted code
Instead of manually doing the check, which is performance-wise bad

For e.g., if I add
    if (addr is locked) {}
To each memory modifying instruction, this is going to be very bad for performance

Which might as well just do plain interpreter instead

Another way I thought of while still being safe, I do a hashmap/hashset of all locked addresses, and then checking if this address is locked is in O(1) time

but from emulation perspective, adding software instrumentation will incur a heavy performance penalty
E.g. imagine u have 500 memory write instructions, for each memory write instruction ull add other, say 2 instructions to check for access bounds or memory lock or whatever, making it 500*2
First it'll blow the memory, and second it'll be slow
Well, I guess theoretically it's impossible to have same performance as native, while also having same hardware specs



# Memory Write
Very fast, but insecure.
 Basically u give it a C buffer array as cpu->RAM, and then u pass it to LLVM and from within LLVM u can do LoadInst/StoreInst to read/write from/to this array pointer, but what if the emulated code does some shady shit and reads beyond the given array (remember stack smashing 😃) and escapes the VM?
I'd instead use my own read/write API that I thoroughly test to make sure it's safer
Tho I'm concerned that adding these checks will mess up the performance
I can make it a bit faster by inlining the call to the external API but that will increase the code size

Inlining example:

Say we have the following:
`fn foo() {`
    `let x = 9;`
`}`

`fn bar() {`
    `foo();`
`}`
Instead we do:

`fn bar() {`
    `let x = 9;`
`}`

I inlined foo inside bar.
Inlining is faster but will basically have to copy this function code everywhere I use it



# MPROTECT

First, u do mprotect to an array of bytes, with protect to READONLY. Then if someone tries to write to that page it will throw a Unix exception (aka Signal). The signal thrown is SIGSEGV, or also known as segmentation fault. In the calling thread, u need to block the SIGSEGV signal (forgot how but it's simple), then do the op that writes to protected data, and if it did try to write to protected data, we delete the JIT block and notify the CPU that it happened.


This is a hypothetical example:

- block sigsegv (so we don't call the sigsegv handler).
- do memory modify instruction (it could be a self-modifying code on a JIT compiled code, or it could be a non protected normal memory location).
- check if sigsegv signal is received on this thread (using sigtimedwait without timeout to be 0 to return immediately).
    - if the signal is received:
        - the instruction was trying to delete a code that is JIT compiled, recompile it after updating the memory.
        - else, just continue

In Windows it's much easier:
    Use VirtualProtect instead:
    Do try and catch and if UnallowedMemoryAccessException is thrown, then someone was trying to write to the JIT compiled memory.

We make an API that hides the complexities under a clean safe API
Bear in mind that the above requires unsafe code for sure, so we need to encapsulate it and PROPERLY test it, with fuzz testing.


Windows simplified it with a simple try and catch, even on the C level
There's setjmp/longjmp where u can jump through function stack frames in C, where u can simulate try and catch, but honestly it's better not use it...it's messed up


# SIMD

One complexity that we might encounter is handling SIMD instructions.

SIMD means u can update many addresses at one time in almost constant time.


Say we got addresses [5,6,...,100] that I need to increment their values, I need to first run a check that these addresses are not restricted, and then I apply (or otherwise call the respective callback). In real memory, this check is not needed, but since we have JIT or caching in general, we must notify the CPUs that a memory change happened, but if we loop through all addresses that's gonna be O(n), i.e. not almost constant as mentioned above.
With SIMD, you can do constant vector arithmetics.
Well, not really constant. I asked ChatGPT and he/she said the O notation is O(n/w) where n is the input size and w is the number of workers.
If we have 100 workers, that's about O(1)