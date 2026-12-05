# Building and verifying rawcopy

## Windows build

The checked-in rawcopy.sln/rawcopy.vcxproj builds rawcopy.cpp using Windows SDK 10.0.19041.0. Toolsets: Win32 v141, x64 v143, ARM v120, ARM64 v141. Install the selected Visual C++ compiler, SDK and resource tools.

Use sibling checkouts of [include](https://github.com/LTRData/include), [libsrc](https://github.com/LTRData/libsrc) and [props](https://github.com/LTRData/props); see their BUILD.md files. The project imports ../props/winstrct.props, debug settings and Properties.props (NO_WINSTRCT_LIB_IMPORT=1). It compiles wconmsgw.cpp, woemprnf.c and wwperror.c directly from libsrc. These repositories do not bundle all external dependencies. Do not add the historical rawcopy variants to the build.

Example from a Visual Studio Developer Command Prompt with matching dependencies:

```bat
msbuild rawcopy.sln /m /p:Configuration=Debug /p:Platform=x64
```

Release configurations use a maintainer-specific absolute signing-property import. For development, use a permitted non-production configuration or a documented local adaptation; do not request credentials or bypass release signing. Rebuild resource/executable outputs from source as appropriate. The example is a checked-in configuration, not a guarantee of build success on an arbitrary SDK.

## Verification

There is no checked-in automated test suite. Use a newly built executable and disposable test files. At minimum for changes to copy logic, compare source/destination bytes or hashes, including lengths smaller than the buffer and nonmultiples of it; test EOF, input/output skips, existing longer outputs (trailing bytes are retained), and piped stdin/stdout with diagnostics on stderr. Cover >4 GiB offsets/lengths where relevant using appropriately provisioned or sparse fixtures.

Exercise differential and sparse modes with preexisting nonzero data and equal/different blocks; verify unchanged regions and actual requested bytes. Test retry/ignore behavior with controlled failures, distinguishing intentional zero substitution/skipped writes from a verified exact copy. Test unbuffered alignment and volume locking only on isolated disposable virtual disks or test devices; locking the input can disrupt its filesystem too. Never use a production disk or a mounted volume containing real data as a test target.

Record exact commands, executable/dependency revisions, toolset/SDK, architecture, outputs and comparison results. Distinguish regular-file, pipe and real device verification. State unavailable configurations and do not infer legacy OS support from a compile/link success.
