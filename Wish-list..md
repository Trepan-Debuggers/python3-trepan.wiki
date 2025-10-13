1. Support the new 3.14 [Safe external debugger interface standardized under PEP 768](https://docs.python.org/3/whatsnew/3.14.html#whatsnew314-remote-debugging)
2. Support VS-code-style interaction, which uses DAP (Microsoft Debug Protocol). See [debugpy](https://github.com/microsoft/debugpy)
3. Support decompilation via [pylingual](https://github.com/syssec-utd/pylingual)
4. Better support for disassembly
5. Update [readthedoc](https://python3-trepan.readthedocs.io/en/latest/) to better describe how debugging works. Some things are slow and can't be fixed. But by describing what's up, it will be at least possible to mitigate slowness by changing the way the debugger is used.
6. Update readthedoc to suggest debugging strategies.
7. Support breakpoints by column number or offset position.

More detail on 5. When you set a breakpoint on a line-oriented position (and, in the future, byline and column or function/method offset), this can be slow. The reason for that is that a debugger has to set a callback for each "line event" and check if that's the right stopping point. This is extremely slow. The newest debugger tries to detect when it can run Python without callback events and do the slow checking only under the function where a breakpoint appears. 
