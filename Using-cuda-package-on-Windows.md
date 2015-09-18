The cuda package works on Windows. However, if you build programs targeting 64-bit architecture, they will crash in the runtime because of the bug in the `ld.exe` linker that is part of GHC distribution. The problem can be relatively easily solved by replacing the linker binary with the patched one.

The binutils release from MSys2 that contains backported fix for the described issue is available here: http://repo.msys2.org/mingw/x86_64/mingw-w64-x86_64-binutils-2.25.1-1-any.pkg.tar.xz

For convienience I extracted the `ld.exe` binary from the package and uploaded it here: https://github.com/mwu-tow/cuda/raw/fixed-ld/ld.exe

For the full discussion about the bug see:
* cuda package bugtracker: https://github.com/tmcdonell/cuda/issues/31
* GHC bugtracker: https://ghc.haskell.org/trac/ghc/ticket/10885
* binutils bugtracker: https://sourceware.org/bugzilla/show_bug.cgi?id=16598

As of writing this article (Sep 2015) all released GHC 64-bit distributions suffer from this issue (including 7.8.4 and 7.10.2). It is expected that any newer release (e.g. 7.10.3 and 8.0) will have this fixed.

The 32-bit GHC distributions work with CUDA correctly without additional workarounds.