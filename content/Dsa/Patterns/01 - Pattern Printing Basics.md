---
title: Pattern Printing Basics
tags:
  - DSA
  - Patterns
  - Loops
---

# Pattern Printing Basics

> [!abstract] What is pattern printing?
> Pattern printing is a way to practice **loops** by printing stars, numbers, or characters in rows and columns.

## The Main Idea

Every pattern has two things:

- **Rows** → how many lines to print
- **Columns** → what to print in each line

```text
* * *
* * *
* * *
```

For this square pattern:

- Rows = `3`
- Stars in every row = `3`

## Core Algorithm

```text
for each row:
    for each column:
        print required character
    move to next line
```

- The **outer loop** controls rows.
- The **inner loop** controls columns/items in a row.

## Example 1: Square Pattern

```text
* * *
* * *
* * *
```

```text
for row = 1 to n:
    for col = 1 to n:
        print "* "
    print new line
```

## Example 2: Right Triangle

```text
*
* *
* * *
```

Notice: the number of stars equals the row number.

```text
for row = 1 to n:
    for col = 1 to row:
        print "* "
    print new line
```

> [!important] Remember
> **Outer loop = rows**  
> **Inner loop = columns / items**

## How to Solve Any Pattern

1. Count the number of rows.
2. Observe what changes in each row.
3. Find the relationship between `row` and `column`.
4. Write the outer loop first, then the inner loop.

## Navigation

**Next:** [[02 - Square Star Pattern]]
