Welcome to the calque wiki!

## Changelog (comparing with grimalschi's calque):
 - Multiline comments (start and end using `###`).
 - Drag&drop API support.
 - The text is saving on exit & loading on entering.
 - Configuration (`#number bignumber`, `#precision 50` for ex.)
 - Styles (`#number default`, `#number monokai`).
 - Fixed [the bug](https://github.com/keyten/calque/commit/4c5c8adedcde9ed36eeed4a7144b048f7fb85d6a) with cloning custom objects.
 - `der(fn, point, [delta])`, `int(fn, a, b, [delta])` functions.
 - `Set` class.
 - Matrices: `diagonal(array)`, `sym(a, b)`, `alt(a, b)`, `commutator(a, b)`, `col(matrix, column, [newcolumn])`.
 - Fractions: `sqrt` support.
 - `Color` class: `color(red, green, blue)`, operators (`+`, `-`, `*`, `/`, `==`).
 - `calc(number, n)` function. Numbers: `pi`, `e`.
 - `fib(n)` for fibonacci numbers.
 - `trib(n)` for tribonacci numbers.
 - `Polynom` class: `polynom(a0, a1, a2...)`, operators(`+`, `*`), `solve(polynom)`.
 - `equalBase(a, b)` for units.
 - `getData(key)` and `setData(key, value)` for storing data.