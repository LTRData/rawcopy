# rawcopy agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md). rawcopy remains in practical use. The active implementation is rawcopy.cpp; other rawcopy*.cpp files are historical variants, not compiled by the current project.

- Preserve exact byte-copy semantics, offsets, lengths, case-sensitive CLI options, default non-truncation of existing outputs, binary stdout and diagnostic stderr. Do not silently change existing scripts or error/exit behavior.
- Verify bounds and 64-bit accounting, short I/O, EOF, buffer lifetimes and alignment. Differential copying must compare real bytes before skipping writes; sparse handling must not leave stale data where zeros were requested. Preserve explicit retry/ignore behavior and report failures honestly.
- Device access can lock/dismount input and output volumes; writes can destroy data. Keep access rights, direction, volume locking and explicit error overrides correct. Test only disposable files and isolated test devices/VMs, never production disks.
- Preserve native API contracts and relevant target architectures. Consult Windows I/O documentation, including unbuffered I/O constraints, and distinguish documented behavior from observed device behavior.
- Use existing shared [include](https://github.com/LTRData/include), [libsrc](https://github.com/LTRData/libsrc) and [props](https://github.com/LTRData/props) rather than duplicating common helpers. Preserve warning policy and local code style.
- Provide focused regression evidence and actual build/test commands; report untested device/architecture paths. Do not claim a complete copy solely from a zero exit code when errors were explicitly ignored.
- Preserve MIT and existing credits. Do not change signing/publishing/release settings or merge PRs without authorization.
