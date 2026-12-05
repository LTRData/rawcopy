# Contributing to rawcopy

Read [AGENTS.md](AGENTS.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). rawcopy remains in practical use; preserve command-line compatibility and existing exact-byte behavior.

Describe the affected mode, input/output type, offsets, size, buffer size, alignment and target Windows/toolchain. Provide a reproducible case with disposable data and expected byte contents. Explain any intentional compatibility change, including non-truncation, stdout/stderr, retry/ignore policy and return values. Do not change the retained variants as a substitute for fixing rawcopy.cpp.

For I/O changes, verify relevant Windows API documentation and independent expected results; exercise boundary lengths, short reads/writes, error paths, sparse/differential behavior and pipes as applicable. Never test against real user disks. Use isolated disposable devices for locking, dismounting or raw-write checks. Distinguish build evidence from device/runtime coverage and report untested configurations.

Follow surrounding style and warning settings, preserve existing credits and MIT license, and avoid unrelated changes. Coordinate shared helper or property-sheet changes in the corresponding repository. Maintainers authorize signing, publication and merges.
