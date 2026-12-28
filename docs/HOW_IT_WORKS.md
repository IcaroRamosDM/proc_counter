# How the procfs counter works

The [kernel module](../proc_counter.c) creates `/proc/proc_counter` with
permissions `0644`. Everyone can read it and the owner can write to it.
A single mutex protects the stored integer and both counters.

## Reading a snapshot

`single_open` and `seq_file` produce a snapshot. `seq_read` returns at most
the requested number of bytes and preserves the file offset between partial
reads. An application reading one byte at a time still gets the complete
message followed by EOF. The read counter counts snapshots, so one snapshot
can span several `read()` calls.

## Updating the value

A nonempty write accepts `reset` or a decimal integer in the range of a C
`int`. The module trims surrounding whitespace. It rejects invalid text,
embedded NUL bytes and writes of 128 bytes or more before changing any state.
An empty write returns zero and leaves the state intact.

A valid integer increments the write counter. `reset` clears the value and
both counters. Each operation holds the mutex only while it reads or updates
shared state. Both language editions of this guide refer to the same source file.

## Checking the behavior

`make` builds the module against the kernel headers selected by `KDIR`.
[The test script](../tests/check_counter.py) requires the module to be loaded
and changes its demonstration state. A successful build alone leaves loading
and runtime behavior untested.
