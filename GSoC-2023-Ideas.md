LFortran is participating again in GSoC 2023 under the [Fortran-lang](https://github.com/fortran-lang/webpage/wiki/GSoC-2023-Project-ideas) organizations.

Below we list developed project ideas listed by priority. The "High Priority" section contains projects that we are especially interested in, as they lie on the critical path to a minimal viable product: make LFortran usable for simpler projects.

However, feel free to propose any project idea that you like to improve [LFortran](https://lfortran.org/), for example by browsing open issues:

https://github.com/lfortran/lfortran/issues

If you are interested in applying, please get in touch with us at either our Zulip chat or our mailinglist:

* https://lfortran.zulipchat.com
* https://groups.io/g/lfortran

We will help answer questions and help with finding and refining a project idea. You do not need to have a prior experience with compilers, we will teach you. It is fun. LFortran is written in C++, but we do not use many advanced features and if you have any programming experience you will be able to pick it up.

Here are a few projects for inspiration. You are welcome to propose your own idea.

# Mentors

Potential mentors:

* Ondřej Čertík
* Gagandeep Singh
* Rohit Goswami
* Thirumalai Shaktivel
* Smit Lunagariya
* Luthfan Lubis

# High Priority

## Compile stdlib, fpm, and other Fortran-lang projects

In this project, the student would work on implementing LFortran features
toward successfully compiling stdlib, fpm, and other Fortran-lang projects.

The project can be any one of the following,

1. Compile with `--symtab-only` mode (Recommended for 18 hours/week sized projects)
2. Compile with normal `lfortran` i.e., without using any extra flags - `stdlib` already compiles with `--symtab-only` mode (though `stdlib/tests` don't work as of now but other than that everything works). For compiling without any flags, the work is in progress. [This gist](https://gist.github.com/czgdp1807/a4ad276fdb42f6ebb043389427fba635) contains instructions to find out the current state. You can do something similar for `fpm` and other Fortran-lang projects. Note that, it would be good to use a specific commit of `stdlib`, `fpm` through out the project, instead of always using the `master`/`main` branches. (Recommended for 36 hours/week sized projects. For `stdlib` we will consider 18 hours/week sized projects because, `--symtab-only` mode is already working to a great extent).
3. Adding support to LLVM backend for `stdlib` - This cannot be done without significantly making progress on second idea (i.e., the above point). So, it is recommended for 36 hours/week sized projects.

__Expected outcomes:__ LFortran can build stdlib and fpm.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

**Mentors** - Gagandeep Singh (Gitlab - [@czgdp18071](https://gitlab.com/czgdp18071))



## Compiling SciPy with LFortran

Compile all Fortran files in SciPy with LFortran. This project involves making improvements to the fixed form parser in LFortran if needed and then mainly implementing the rest of the semantics that is needed to compile the Fortran files with LFortran.

Being able to compile SciPy with LFortran would make a huge impact on both LFortran and SciPy.

__Expected outcomes:__ LFortran can compile all Fortran code in SciPy.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

**Mentors** - Ondřej Čertík



## Allow running Fortran in the browser

We have LFortran running in the browser using WASM here: https://dev.lfortran.org/, the goal of this project would be to improve the user interface. Here is a list of issues that the project can work on fixing: https://github.com/lfortran/lcompilers_frontend/issues

This project would entail working with LFortran, LLVM, Emscripten,
and Webassembly to allow running Fortran in the browser.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

**Mentors** - Ondřej Čertík

## Language Server

This project would be used to first serialize the ASR and then use it within a language server.

__Expected outcomes:__ LFortran can be used as a Fortran language server that can be used in other software such as source code editors and IDEs.

__Skills preferred:__ Fortran and C++ programming

__Difficulty:__ intermediate, 350 hours

__Mentors:__ Ondřej Čertík ([@certik](https://github.com/certik))


## Implementation of features on the ASR and LLVM level

The roadmap https://gitlab.com/lfortran/lfortran/-/issues/272 issue contains a list of Fortran features that we want implemented. Each feature should be implemented at the ASR level and in the LLVM backend to be complete. If AST is missing for a given feature, then it has to be implemented also.

Here you can pick a feature or a set of features from the list and propose it as a GSoC project. In other words, this project idea can accommodate multiple student projects.

List of resources for more information and background:

* [ASR.asdl](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/grammar/ASR.asdl), the comment at the top explains the design motivation
* [asr_to_llvm.cpp](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/src/lfortran/codegen/asr_to_llvm.cpp) is the LLVM backend
* [ast_to_asr.cpp](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/src/lfortran/semantics/ast_to_asr.cpp) is the AST -> ASR conversion where all semantics checks are being done and compiler errors reported to the user
* [Developer Tutorial](https://docs.lfortran.org/developer_tutorial)

If you have any questions, please do not hesitate to ask, we can discuss or provide more details.

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik))

# Medium Priority

## Improve x86 code generation

LFortran has a very fast x86 code generation backend implemented in [asr_to_x86.cpp](https://gitlab.com/lfortran/lfortran/-/blob/e53817bf2c44eccf83aa50f12c395954089f895c/src/lfortran/codegen/asr_to_x86.cpp) which allows very fast compiling (many times faster than going via LLVM). The x86 backend does not do any optimizations, so it is meant to be used in Debug mode only. As every backend in LFortran, the backend receives the code as [ASR](https://gitlab.com/lfortran/lfortran/-/blob/0391231553932e7df230c7c88bc05528d5348f85/grammar/ASR.asdl), and it recursively walks over each ASR node and generates x86 machine code.

The purpose of this project would be to extend this backend to cover more Fortran features.

If you have any questions, please do not hesitate to ask, we can discuss or provide more details.

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik))

## Parser + ASR (for F2PY)
Enhance the frontend parser to allow for more generic extensions and keywords. In particular, parsing the `pyf` or signature file format consumed by F2PY. This would mean that SciPy can be directly transformed to the ASR representation without a fixed form parser. 

This also involves adding nodes to the ASR itself.

*Difficulty*: intermediate, 350 hours

__Expected outcomes:__ LFortran's ASR is improved such that it can parse the `pyf` format consumed by F2PY.

__Skills preferred:__ Fortran and C++ programming

__Mentors:__ Rohit Goswami ([@HaoZeke](https://github.com/HaoZeke))

# Low Priority

## Automatic Fortran to Python wrapping

Add a backend to LFortran that automatically exposes (eventually all) Fortran module contents to Python. Similar to how f2py works, but using a robust production level parser and semantic analysis from LFortran.

__Related issues:__
- [lfortran#133](https://gitlab.com/lfortran/lfortran/-/issues/133): Automatic wrappers Fortran -> Python

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),


## Finish the automatic formatter (lfortran fmt)

Here is a list of issues that should be fixed in order to make automatic formatting via `lfortran fmt` more useful: https://gitlab.com/lfortran/lfortran/-/milestones/2. This project could work on fixing those and implement other improvements in order for `lfortran fmt` to work on some projects such as `stdlib`.


__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),

## Allow to use gfortran compiled module files

There is a prototype parser for gfortran module files here: https://gitlab.com/lfortran/lfortran.py/-/blob/7a3b356122174d291562a5c47f0d2c9dc3b183da/lfortran/adapters/gfortran/mod.py. Port it to C++ and the current LFortran, and then allow such modules to be "used" in LFortran.

__Related issues:__
- [lfortran#52](https://gitlab.com/lfortran/lfortran/-/issues/52): Allow to "use" modules compiled by gfortran

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),


## Roundtrip Parser

Modify one of the following Fortran parsers as a roundtrip parser, which can recreate the original source code by fully capturing formatting data (case-sensitive variable names, whitespace, comments, etc.) alongside the syntactically essential content. The goal would be to develop code that both LFortran and Flint could use.

- [LFortran](https://lfortran.org/)
- [Flint](https://github.com/marshallward/flint/)

__Mentors:__
Ondrej Certik ([@certik](https://github.com/certik)),
Marshall Ward ([@marshallward](https://github.com/marshallward))