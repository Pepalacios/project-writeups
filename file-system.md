# File system in C

**San Francisco State University, operating systems course, fall 2022. Team project.**

We built a small file system that lives inside a single 10 MB volume file, with an interactive shell to use it. The course supplied the low-level block read/write code and the starter shell.

## How it works

- **Volume control block:** block 0 stores the volume's size, layout and a signature, so the system knows whether the volume is already formatted.
- **Free space:** a bitmap uses one bit per 512-byte block to track what's in use.
- **Directories:** each entry stores a name, parent, type, size, starting block and timestamps.
- **Paths:** a parser handles absolute and relative paths and checks that each parent directory exists.

## What worked at submission

| Status | Commands |
|---|---|
| Working | `ls`, `md`, `rm`, `mv`, `touch`, `pwd` |
| Partly working | `cd` |
| Not finished | `cp`, `cat`, `cp2l`, `cp2fs` |

The unfinished commands all depend on reading and writing file contents, which we didn't complete before the deadline.

## What I took from it

- Looking at the raw volume in a hex dump was the only reliable way to see whether the formatting code worked.
- Path parsing took about two weeks. Once it was right, the other directory functions were much simpler.
- We left file reads and writes too late. I'd start the riskiest part first next time.

**Tools:** C, GCC, Make, Linux
