# FUSE in VUOS: performance of `vufuse` and `fuse`

---

## Overview

VUOS supports file systems in user space in two ways:

- **`vufuse`** ([tutorial](../tutorials/vufuse.md)) emulates the libfuse high-level API.
  The file system implementation is a `vufuse` submodule, a shared library loaded by `umvu`
  (e.g. `vufuse2fs`, `vufusefatfs`).
- **`fuse`** ([tutorial](../tutorials/vudevfuse.md), `vudevfuse` in the source code)
  emulates the `/dev/fuse` device of the Linux kernel. Unmodified FUSE daemons run as
  processes under `umvu`.

This page compares their performance, with the kernel FUSE support as the reference.

---

## Setup

The same file system implementation, `fuse2fs` from e2fsprogs, runs in all the cases:

| mode | what runs |
|---|---|
| kernel FUSE | the `fuse2fs` daemon on the Linux kernel `/dev/fuse`, no `umvu` |
| `vufuse` | `umvu` + `vufuse` + the `vufuse2fs` submodule |
| `fuse` | `umvu` + `fuse` + the `fuse2fs` daemon on the virtual `/dev/fuse` |
| umvu, plain dir | a plain directory accessed under `umvu`: the cost of `umvu` alone, no FUSE |

- File system: ext4 image of 1 GB, no journal.
- Host: Linux 6.12 (Debian 13), libfuse 3.17.
- VUOS: devel branch, December 2026.
- Each workload was run 3 times; the tables show the median.

Workloads:

| workload | description |
|---|---|
| mount | until the image content is visible |
| seqwrite | `dd` writes a 256 MB file, `bs=1M` |
| seqread | `dd` reads the same file, `bs=1M` |
| untar | extracts 2000 files of 4 KB into 20 directories |
| stat | `find -printf` over the tree |
| readall | `find -exec cat {} +`: reads every file |
| rename | renames every file, from a single process |
| rm | `rm -rf` the tree |
| umount | until the unmount completes (including the daemon's exit for kernel FUSE and `fuse`) |

---

## Results

Median time in ms:

| workload | kernel FUSE | `vufuse` | `fuse` | umvu, plain dir |
|---|---:|---:|---:|---:|
| mount | 56 | 13 | 63 | – |
| seqwrite | 457 | 267 | 1221 | 172 |
| seqread | 41 | 116 | 1024 | 42 |
| untar | 393 | 452 | 4323 | 200 |
| stat | 51 | 102 | 923 | 52 |
| readall | 249 | 504 | 3490 | 301 |
| rename | 198 | 284 | 3282 | 65 |
| rm | 137 | 217 | 2510 | 82 |
| umount | 6 | 8 | 117 | – |

- `vufuse` is close to kernel FUSE: from 0.2 to 2.8 times its time. It is faster
  on mount and seqwrite.
- `fuse` is 5 to 15 times slower than `vufuse`.

---

## Why `fuse` is slower

With `vufuse` the file system code runs inside `umvu`: a system call of a process on a
`vufuse` file system becomes a function call in `umvu`, and the I/O of the file system
code on its image file is not traced.

With `fuse` every request is a round trip through a traced process:

1. `umvu` queues the request on the virtual `/dev/fuse`;
2. the daemon gets it with a `read` on `/dev/fuse`, which `umvu` traces and serves;
3. the daemon processes the request: its own system calls (e.g. `pread`/`pwrite` on the image file) are traced too;
4. the daemon sends the reply with a `write` on `/dev/fuse`, traced and served by `umvu`.

Tracing a system call costs about 20 µs (e.g. 32768 writes of 4 KB on a real file take
79 ms on the host, 715 ms under `umvu`). `fuse2fs` accesses its image in small blocks,
so this cost dominates its sequential I/O: offering larger requests
(`FUSE_MAX_PAGES`, 1 MB instead of 128 KB) makes no measurable difference.

A `read` on `/dev/fuse` while no request is pending blocks the daemon. `umvu` handles it
as a _slow call_: a waiter, created with `clone(CLONE_VM)`, polls the device and wakes up
`umvu`'s main loop when a request arrives. Calls whose event has already happened
(e.g. a request already queued) do not need a waiter and run immediately.

A multithreaded daemon has a further small cost: a request wakes all the threads waiting
on `/dev/fuse`. With 300 `stat` calls a multithreaded `fuse2fs` is about 15% slower than
a single-threaded one (`fuse2fs -s`).

---

## Which one to use

- `vufuse` when a submodule exists for the file system and performance matters.
- `fuse` to run any existing FUSE daemon _as-is_, with no VUOS-specific code. It is about an
  order of magnitude slower than `vufuse`, which is acceptable for normal interactive use.

The remaining cost of `fuse` is the general cost of tracing system calls in `umvu`,
not a specific limit of the `fuse` module.
