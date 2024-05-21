Various facts that have emerged in the course of my familiarization with ECS are compiled here.

### Calling Conventions

The Eigen Compiler Suite assumes its own calling convention across all targets. The existing compilers pass all arguments on the stack in reverse order with suitable alignments. Results are returned in the result register if possible or using a hidden parameter otherwise. [[source]](https://software.openbrace.org/projects/ecs/activity?from=2024-05-20)

The goal of a single calling convention was to have a compiler that is completely independent from its runtime environment.

A compiler can implement a different calling convention to a certain degree supported by the IR code; however e.g. passing arguments in registers is not supported. [[source]](https://software.openbrace.org/projects/ecs/activity?from=2024-05-21)

Integrating existing C libraries or system calls therefore generally requires stubs, usually implemented in Eigen assembler (see e.g. win32run.asm in the runtime directory). [[source]](https://software.openbrace.org/projects/ecs/activity?from=2024-05-20)

### Intermediate code

The compiler front and backends of the Eigen compiler suite communicate by means of a text based intermediate representation (IR). There is no binary representation of the IR.

The instructions of the IR code are a very "thin" abstraction of the actual machine code instructions of the supported architectures. A call instruction for example just jumps somewhere and makes the address of the next instruction available for jumping back. It typically maps directly to the call instruction of the target architecture. The same holds for basically all other instructions. [[source]](https://software.openbrace.org/projects/ecs/activity?from=2024-05-21)

The compiler backend has information about the specific target, which it shares with the compiler frontend. Here is e.g. an example from compiler.cpp:

```
static AMD64::Generator generator {diagnostics, stringPool, charset, AMD64::LongMode, true, true};
static Oberon::Platform platform {generator.layout};
static Oberon::Emitter emitter {diagnostics, stringPool, charset, generator.platform, platform};
```

Oberon::Platform and Oberon::Emitter are part of the frontend and receive a reference to Generator::layout and Generator::platform (AMD64::LongMode in the present case). With this information the Oberon::Emitter can e.g. generate integers and pointers with the right size and alignment. The generated IR code then includes specific offsets and is thus not platform agnostic.

It is possible to generate platform agnostic IR code by using the intsize, intalign, fltsize, fltalign, ptrsize, ptralign, funsize, funalign, retsize, retalign, lnksize, and stackdisp constants together with assembler expressions. [[source]](https://ecs.openbrace.org/manual/manualse113.html#x142-78400023.3.4) 

### Performance of the generated machine code

The Eigen Compiler Suite does not (yet) include optimizers. But the generated code is still significantly faster than unoptimized GCC or than TCC. The Hennessy benchmark suite is about factor 2.5 slower than the same code optimized with GCC 4.8. [[source]](https://software.openbrace.org/projects/ecs/activity?from=2024-03-28)

### Eigen Oberon Compiler

The Eigen Compiler Suite includes an Oberon compiler, which claims to be compatible with Oberon-2. 

There are a few things to note though:

* There is (currently) no garbage collector; records and arrays allocated with NEW() have to be explicitly disposed with DISPOSE().
* The compiler implements an extended/modified version of Oberon-2; there are e.g. unsigned integer types, and typechecks are stricter than in the original Oberon compilers. Existing Oberon code is therefore not expected to compile and run without significant changes. [[source]](https://software.openbrace.org/boards/16/topics/133)


