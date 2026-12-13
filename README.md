# Windows Binary Reverse Engineering & Code Injection

Reverse engineering of the Windows Minesweeper executable (`winmine.exe`, 32-bit PE). Analyzed how the game stores and plants mines, modified its behavior, and injected new code through a custom PE section. All findings were verified through static analysis and runtime debugging.

> **Educational project** completed as a university exercise. The only network activity is a request to `127.0.0.1`. Modified executables are not included in this repository.

**Full write-up (Hebrew, with screenshots):** [write_up.pdf](write_up.pdf)

## Tools

IDA Pro · Debugger + Hex View · CFF Explorer · Python (local HTTP server)

## What I Did

1. **Mines as flags:** Traced `rand` to locate the mine-planting code, analyzed the board's memory layout, and patched an instruction to display all mines as flags.
2. **Single mine:** Located the mine count and patched the corresponding instruction to make the game plant only one mine.
3. **Code injection – MessageBoxW:** Added a new executable PE section containing assembly code and UTF-16 strings, then redirected execution to display a message box before resuming the original program flow.
4. **Code injection – HTTP request:** Resolved `WinExec` at runtime using `LoadLibraryA` and `GetProcAddress`, then executed `curl` against a local HTTP server. Verified the request through the server log.

## Skills

x86 Assembly · Reverse Engineering · PE Format · WinAPI · Code Injection · Memory Analysis · Static and Dynamic Analysis
