# fortfuzz

Tests programs with random input and finds a small example for each failure. A library in Fortran, used through `fo test` of [fo](https://github.com/lazy-fortran/fo).

**State:** planned.

| Source of input | For |
|---|---|
| values from a fixed seed, within the contract of a procedure | procedures |
| changed copies of real files | readers of files |
| sentences of a grammar of [fortgram](https://github.com/lazy-fortran/fortgram) | parsers |
| valid programs with a known result | compilers |

[PLAN.md](PLAN.md) describes design and order, the [design of the toolchain](https://github.com/lazy-fortran/.github/blob/main/TOOLCHAIN.md) the borders to the other projects.

MIT license.
