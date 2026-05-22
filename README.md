# The Answer to The Rising Sea

A working solution set for Ravi Vakil's _The Rising Sea: Foundations of
Algebraic Geometry_, including a complete compiled PDF and the LaTeX source used
to build it.

Exercise statements are not reproduced. Solutions are keyed by exercise number.

## Complete Answer Book

The compiled complete answer book is available at:

- `solutions/complete/complete-solutions.pdf`

The LaTeX entry point is:

- `solutions/complete/complete-solutions.tex`

## Build

Install a TeX distribution with `latexmk`, then run:

```bash
cd solutions
make complete
```

This rebuilds `solutions/complete/complete-solutions.pdf`.

## Source Layout

- `solutions/common/`: shared preamble and macros.
- `solutions/complete/`: complete answer book entry point and generated PDF.
- `solutions/part1/` through `solutions/part6/`: chapter source files used by
  the complete answer book.

## Notes

The original book PDF and extracted text are intentionally not included in this
repository. This is a working draft and may contain errors.
