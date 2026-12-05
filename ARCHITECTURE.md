# rawcopy architecture

rawcopy is a native Windows byte-stream copying utility, not a filesystem-aware imaging format or a transactional copy mechanism.

| Area | Responsibility |
| --- | --- |
| rawcopy.cpp | CLI, size/offset parsing, handle opening, device setup, copy loop, progress and errors |
| Properties.props and rawcopy.vcxproj | Build selection, shared settings, source dependencies |
| rawcopy.rc / rawcopy.rc.h | Executable resources |
| Other rawcopy*.cpp | Retained implementation variants, not active project sources |

Input and output may be files, devices, pipes or standard streams. The copy pipeline opens handles, applies explicit input/output skips and device options, transfers bounded buffers and reports results. Keep offset/length accounting independent of buffer boundaries; standard output may carry binary bytes. Device locking and dismounting are operations on both input and output, not merely write-side safeguards.

The default mode overwrites output bytes without automatically truncating a longer existing destination. Differential mode (-D) compares output contents and writes differing data, not a separate patch image. Sparse mode (-s) may avoid zero writes beyond the original output length where supported. Preserve zero/data semantics in existing regions and distinguish allocation optimization from logical contents. Unbuffered modes require correct offsets, lengths and buffer alignment. Retry/ignore options deliberately alter error handling; ignored reads substitute zeros and ignored writes skip regions, so successful completion under those options is not evidence of byte-for-byte recovery.

Shared Windows helpers are obtained from include and selected libsrc sources; props supplies common build settings. The current project compiles wconmsgw.cpp, woemprnf.c and wwperror.c and suppresses automatic WinStructured library imports. Fix shared helper issues at their source where appropriate.

There is no format/metadata preservation layer, no rollback and no standalone test suite. Treat real devices, raw volume operations and explicit destructive output as safety boundaries. Verify the actual Windows API behavior and representative architecture/device configuration before changing native I/O paths.
