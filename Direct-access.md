For every SDK UniG provides 2 classes - one is a direct wrapper for the DLL and the other one just renames a few functions of the wrapper and adds methods.

For example, when you call `Led.Init()` (the main class), UniG calls `dLed.LogiLedInit()` (the direct wrapper class) which calls `LogiLedInit` in the native library.

The direct wrapper class's name is prefixed with `d` (e.g. `dArx` for the `Arx` class).
