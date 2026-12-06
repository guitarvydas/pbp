# Port PBP Kernel to C
## Overview
The PBP kernel is written in a meta-language called `.rt`.

This project is an attempt to generate a C version of the kernel in addition to the stock versions in Python, Javascript and Common Lisp

### RT Source Code
#### preamble.rt
#### eh.rt
#### gensym.rt
#### mevent.rt
#### connector.rt
#### templates.rt
#### container.rt
#### leaf.rt
#### jit.rt
#### stock.rt
#### start.rt
## Project Phases
### Phase 1 - Extractor
The C port is different from the other ports because C is statically typed and the other languages are dynamically typed.

In C, you have to annotate every variable/struct/function with type information.

I find that it makes code hard to read when type annotations are included in the source code.

This phase is an attempt to annotate types in a way that keeps the original source code clean and tidy, while making the type annotations available to the transpilation processor.

I built a separate pass that extracts from the `.rt` files all of the variables/structs/functions from the source code and creates forms that need to be filled out with type information. Empty forms have the suffix `.ty`. For example, the source file `mevent.rt` is converted into an adjunct file `mevent.ty`.

Much of the type information could be automatically inferred, but it took only a few hours to fill out the forms by hand, hence, it was deemed not to be worth the bother to write extra code to automate this step. Note that, in most standard statically typed languages, we have to insert annotations by hand anyway, e.g. `int x;`. 

In phase 1, this is no different from what we normally do - manually annotate source code with types - except that we keep the annotations in separate files, instead of cluttering up the source code with this information.

In this experiment, I've chosen to use the suffix `.tyty` to signify forms that have been filled out with type information. The workflow overwrites `.ty` files every time we run a build. We want to preserve our work across builds. During every build, `mevent.rt` is processed to produce `mevent.ty`. I manually copy `mevent.ty` to make another file called `mevent.tyty` and insert type annotations into that file. `mevent.tyty` is untouched by the build process.

The `.tyty` files are simple text files with most of the code removed, leaving only variables/structs(defobjs)/functions in the file, along with some context info, like `if-then-else` code and comments. Every id that needs to be annotated is succeeded by the `≡` symbol

The type syntax is:
- `id ≡ ~` signifies that `id` is a procedure, i.e. a function that has no return value
- `id ≡ @TypeName` signifies that `id` contains a reference (pointer) to an item of type `TypeName`. The name of the type must correspond to a `defobj` declaration somewhere else in the source code. The details of the type are specified in the `defobj` declaration.
- `id ≡ λ@TypeName` is a reference to a procedure or function created by `defn` somewhere else in the source files.
- `id ≡ TypeName` signifies that the id is of type `TypeName`. `TypeName` is only a symbol and expands differently depending on the target language. For example, in Python `@TypeName` and `TypeName` produce the same text, wheres in C, `TypeName` might produce a `typedef` and `@` is converted to `&`

#### Example
```
defobj Eh {
    ...
    owner ≡ @Container                         #line 22
    ...
    handler ≡ ~Handler                         #line 27
    reset_instance_data ≡ Freset               #line 28
    ...
}
```

- `Owner` is declared as a pointer to a Container object.
- `Handler` is declared as a pointer to a Handler type of procedure which is assumed to be typedefed manually in the C host code. In this case, since no `@` is given, the typedef must define a pointer to a function type.
- `Reset_instance_data` is declared to be of type `Freset`. By my convention, a prefix of `F` means function/procedure. `Freset` is assumed to be manually typedefed in the host C code.

### Extractor
The extractor simply inhales each source file and exhales a type annotation form `.ty`. This is done as the first pass of the main workflow (see `@makec_pass1`). This generates the `.ty` files. The programmer is expected to complete the `.ty` forms before invoking subsequent passes.

The extractor details are seen in `extractor.drawio` which is mostly a clone of the main transpiler in `kernel.drawio`. The main workhorse is the part `Extract for Typing`. It uses `extractor.ohm` and `extractor.rwr`. `Extractor.ohm` is the front end grammar and should be a clone of the main grammar `emit.ohm` (note to self, why a copy? why not exactly emit.ohm? Probably just a historical bauble - it was probably easier to simply clone the file and to assume that any changes I might want would be possible. This was experimental and I didn't yet know what I was going to change. A production version should be DRYed (Don't Repeat Yourself) with emit.ohm, so that there is only one master copy of the grammar to maintain). 

`Extractor.rwr` - the rewrite script - is just a clone of `emitPython.rwr` and modified to output only the details needed to make a type annotation form.

`Extractor.drawio`
`extractor.ohm` `extractor.rwr`
#### Status
### Phase 2 - build parser for rJSON
#### Status

### Phase 3 - move parser generator to a stand-alone project
#### Status

### TODO - Integrate
