# Language Documentation

This document describes the grid-based programming language interpreted by the provided Python interpreter.  
The language operates on a **10×10 grid** of cells, each storing an integer value in the range **-1 to 256** (see *Value semantics* below).

## Program Format

- A program is a string containing commands.
- Commands are case‑sensitive and consist of a single letter followed by parentheses with optional arguments.
- Whitespace (spaces, newlines) is ignored **except** inside argument lists.
- Arguments are zero‑based column and row indices: `(x, y)`.  
  Valid range: `x` = 0…9, `y` = 0…9.

## Value Semantics

- Cells normally hold values 0…255.
- Increment (`i`) and decrement (`d`) are performed **modulo 257**.
- After a modulo operation, if the result would be **256**, the cell is set to **-1**.
- A cell with value **-1** is considered a *terminator* – it affects loop behaviour (see `f` command).
- The `p` command reads a cell as a character using `chr(value)` **only if** the value is **not -1**. Cells with -1 are ignored.

## Commands

| Command | Syntax       | Description |
|---------|--------------|-------------|
| `i`     | `i(x, y)`     | Increment cell `(x, y)` modulo 257. |
| `d`     | `d(x, y)`     | Decrement cell `(x, y)` modulo 257. |
| `w`     | `w(x, y)`     | Write the first character of the input buffer into cell `(x, y)` (ASCII code). The character is removed from the buffer. If the buffer is empty, the command does nothing. |
| `s`     | `s(x, y)`     | Set the *current position* for the loop condition. The interpreter remembers `(x, y)` for the next `f` loop. |
| `f`     | `f[ … ]`      | **While loop** – executes the block inside `[` … `]` repeatedly **as long as** the cell at the current position (set by the most recent `s`) is **not -1**. If no `s` was executed before, behaviour is undefined. Nested loops are supported. |
| `p`     | `p()`         | **Print** – collects all non‑(-1) cells from the grid, row by row (from top to bottom, each row left to right), converts each value to a character, and appends them to the program’s output string. The output is returned by `run_code()`. |

## Loops ( `f` )

- A loop begins with `f[` and ends with `]`. No other characters (except whitespace) may appear between `f` and `[`.
- Before entering a loop, you must set the *current position* using an `s(x, y)` command. The loop checks the value at that exact cell.
- If the cell value is **-1**, the loop is skipped entirely.
- Inside the loop, any commands (including nested `f` loops) are allowed. The loop repeats until the cell becomes `-1`. The cell value can be changed inside the loop using `i`, `d`, or `w`.
- After the loop ends, execution continues after the matching `]`.

## Input / Output

- **Input**: passed as a string (`bufer` argument to `run_code`). The `w` command consumes characters from the beginning of this buffer.
- **Output**: the `p` command accumulates a string that is returned by `run_code`. Multiple `p` calls concatenate their results.

## Interpreter API

The `run_code(program, bufer="")` function:
- `program` – source code string.
- `bufer` – input string (default empty).
- Returns the accumulated output from all `p()` commands.

## Examples

### Increment a cell and print
```python
run_code("i(0, 0) " * 32 + "p()")   # chr(32) → space
```

### Write from input
```python
run_code("w(0, 0) p()", "A")   # returns "A"
```

### Simple loop (copied from tests)
```python
run_code('''
i(2, 0) i(2, 0) i(2, 0)
s(2, 0)
f[
   i(0, 0) i(0, 0) i(0, 0) i(0, 0) i(0, 0) i(0, 0) i(0, 0) i(0, 0)
   d(2, 0)
]
d(1, 0)
p()
''')   # returns a single character (ASCII 32)
```

## Notes

- The grid size (10×10) is fixed.
- If a command refers to coordinates outside the grid, it is silently ignored.
- The loop command `f` does **not** take explicit coordinates – it always uses the coordinates set by the last `s` command.
- Cell value `-1` is both a sentinel for loops and a marker that prevents printing.
