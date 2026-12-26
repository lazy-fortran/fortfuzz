# Plan of fortfuzz

## Design

- Each test is defined by a seed. The same seed gives the same input with every compiler and on every system.
- A failure is made smaller step by step as long as it still fails, and is then stored as an ordinary test.
- `require` of a contract limits the input, `ensure` is the check afterwards.
- fortfuzz creates, judges and reduces. Running in the background, limits of time and memory, and storing belong to fo.

## Steps

1. [ ] Random numbers, texts and changed files, with reduction. First user: the readers of [fortstd](https://github.com/lazy-fortran/fortstd). Done when a planted error in the JSON reader is found and
       reduced to at most 20 bytes.
2. [ ] Expressions and small programs in Core with a known result. It replaces the random tests in Python of ffc and FortOS.
3. [ ] Sentences of any grammar of fortgram. FortFront and other compilers have to accept them, apart from constraints that the grammar does not contain.
4. [ ] Input from contracts, after they are part of the tree of FortFront.
5. [ ] Whole programs of Fortran 2018, compared between ffc, gfortran, Flang and LFortran.
6. [ ] Guided by coverage, if the steps before miss errors that this finds.
