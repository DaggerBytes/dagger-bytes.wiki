# What is DaggerBytes?
* DaggerBytes is the first middle-man virtual assembly language, that provides a framework with APIs to decouple target language from the host for easy plug and play.
* A user does not want to write assembly for each target for each host architecture.
* A user can now easily add new targets to their emulation by using DaggerBytes to convert their target assembly code into DaggerBytes assembly, rather than manually injecting binaries in memory.
* * DaggerBytes then gets converted to the virtual assembly of the backend the user chooses (JVM, .NET, etc)
* * DaggerBytes then plants that converted assembly into the backend.
* * The user's chosen backend will take care of generating the binary.

* This enables the user to no longer concern themselves with writing host specific assembly as DaggerBytes will take care of this.

# How does DaggerBytes "execute" the target assembly?
* Target ASM -> DaggerBytes virtual ASM -> the backend of choice virtual ASM (e.g. JVM, WASM, .NET, ...etc.) -> Host ASM


# Which machines are supported?
* DaggerBytes supports both Stack Machines and Register Machines.


# Analogy using JVM, LLVM IR, Clang, GCC:
* Java and JVM, with it's AOT (ahead of time) build once, run anywhere by converting the code to be readable by the current host. 
* LLVM is used to develop front end languages, and used as a backend for instruction set architecture.
* With the introduction of LLVM, one only need to care about the language specs, and let LLVM take care of converting it to the host architecture.
* Say someone wants to compile their C++ code to x86 64, or to ARM, or to WASM, they just need to write C++ to LLVM IR (a generic ASM language), and then * * LLVM will consume LLVM IR and output the host of choice.
* * LLVM IR allows a user to write any language to it, and it will take care of the conversion to the user's host.

* Clang is front end that generates LLVM IR (LLVM virtual assembly), and LLVM takes care of the rest.
* GCC is the fullstack

# Why Rust?
* Security
* Compile-time garbage collection
* Compile-time data race prevention (mutable references only one at a time)


# Relationship with QEMU:
* QEMU is designed as an executable emulation tool with a main function that gets executed, needing command line args
* Since the design is a tool, QEMU cannot be easily used, embedded or automated in a language

# Relationship with Unicorn:
* Unicorn is an emulation framework/library built on top of QEMU
* QEMU acts as the runtime for Unicorn

# What can DaggerBytes be used for?
* "Azure" like systems
* CPU Emulation
* QEMU competitor
* Virtual Machines
* Virtualization/Emulation Tools
* Parallel Computing
* Browser

# Codebase Architecture/Design:
* Compiler Definition = Initializer at the beginning for user to specify target type specifications (eg: register based machine, 32 bit, ...etc) so certain flags/features/APIs will be turned on/off.
* When library is being built, user gets to choose which target type (similar to WASMER crate in rust, where you choose backend)
* * E.g. store_val_into_reg(reg_num, val) will not work if ur machine is a stack machine
* * Meanwhile push_int(int_val) will work