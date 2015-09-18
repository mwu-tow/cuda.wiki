The cuda package works on Windows. However, if you build programs targeting 64-bit architecture, they will crash in the runtime because of the bug in the `ld.exe` linker that is part of GHC distribution. The problem can be relatively easily solved by replacing the linker binary with the patched one.



