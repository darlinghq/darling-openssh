# darling-openssh

## Upstream URL

https://github.com/apple-oss-distributions/OpenSSH/tree/OpenSSH-354.120.2

The tree is Apple's `OpenSSH-354.120.2` (2026-06-05), which is Apple's newest release and
OpenSSH 9.x.  `CMakeLists.txt`, `README.md`, `.gitignore` and `sshd-keygen-wrapper.c` are
Darling's own; everything else is Apple's, with one exception - `openssh/readpass.c`
defines the `RPP_*` constants under `#ifdef DARLING`, because
`openbsd-compat/readpassphrase.h` is not reachable in this build.

The source lists in `CMakeLists.txt` follow Apple's `OpenSSH.xcodeproj` targets of the same
name, including the OpenSSH 9.8 split of `sshd` into the privileged listener plus
`sshd-session` and `sshd-auth`, which are installed in the guest's `/usr/libexec` where
`pathnames.h` points.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).