# Quad

A small Go program that draws a rectangle in the terminal from two numbers: width and height.

## What it does

`QuadA(x, y)` prints a box made of `o` corners, `-` top and bottom edges, and `|` sides.

- If `x` or `y` is zero or less, it prints nothing.
- If `y` is 1, it prints only one line.

`main.go` calls `QuadA(10, 6)`, which prints a box 10 wide and 6 tall:

```
o--------o
|        |
|        |
|        |
|        |
o--------o
```

The code has comments that walk through the logic step by step.

## Built with

- Go (standard library only)

## How to run

```bash
go run main.go
```

To draw another size, change the numbers in `main()`.
