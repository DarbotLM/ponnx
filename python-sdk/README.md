# Python runtime SDK

The DarbotLM Python runtime SDK is maintained here. Its distribution, import
and console command retain the name `fonnx` for existing consumers. The root
project builds the `onnx` library separately.

The SDK comes from [DarbotLM/fonnx at 91b6341](https://github.com/DarbotLM/fonnx/tree/91b6341/src/fonnx)
under its MIT package license. Published 0.9.5 wheel URLs still point to their
original release. The native F# runtime remains in [FONNX](https://github.com/DarbotLM/fonnx).

From this directory, use a Windows x64 CPython 3.15 environment (3.15.2 or later).
The package configuration includes the original native wheel index.

```powershell
uv sync --extra onnx
uv run --no-sync fonnx info
uv run --no-sync fonnx doctor
```

Use [PowerTorch](https://github.com/DarbotLM/PowerTorch) for PowerShell orchestration.
