# RM Agent local models

Files for the built-in local model of Real Memory AI Agent (VS Code, command line and browser extension). The agent downloads what it needs from the [v1.0.0 release](../../releases/tag/v1.0.0), checks each file, and runs the model on your own computer. No account, Ollama, Python or Docker is needed, and nothing you type leaves your computer.

You normally do not download anything here by hand: choose **Built-in local model** as the provider, or run `rmai local-model use`.

## Models

| Model | Files | Size | Free memory needed | Good for |
| --- | --- | --- | --- | --- |
| Qwen3.5 4B (default) | `Qwen3.5-4B-Q4_K_M-00001-of-00002.gguf`, `-00002-of-00002.gguf` | 2.7 GB | about 5 GB | Everyday agent work: chat, edits, fixes, small features |
| Qwen3.5 2B | `Qwen3.5-2B-Q4_K_M.gguf` | 1.3 GB | about 3 GB | Chat and simple one-file tasks on small computers |

Both are GGUF files with Q4_K_M quantization. The 4B model is split in two because a release file can be at most 2 GB; llama.cpp opens the first part and finds the second one next to it.

## Engine

[llama.cpp](https://github.com/ggml-org/llama.cpp) build b13000, unchanged, for Windows, macOS and Linux on x64 and arm64. The Windows and Linux builds use the graphics card through Vulkan when there is one and the processor otherwise. The macOS builds use Metal on Apple silicon.

On Windows the engine needs the free Microsoft Visual C++ runtime, which most computers already have. If it is missing: `winget install Microsoft.VCRedist.2015+.x64` (or `.arm64`).

## Check a file

`SHA256SUMS.txt` in the release lists the hash of every file.

## Licences and origin

| Part | Licence | Origin |
| --- | --- | --- |
| Qwen3.5 2B and 4B | [Apache 2.0](licenses/Qwen3.5-Apache-2.0.txt), Copyright 2026 Alibaba Cloud | [Qwen](https://github.com/QwenLM), converted to GGUF by Unsloth. The 4B file was then split in two; the weights are unchanged. |
| llama.cpp | [MIT](licenses/llama.cpp-MIT.txt) | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) |
| LLVM OpenMP runtime (inside the engine archives) | [Apache 2.0 with LLVM exceptions](licenses/LLVM-OpenMP.txt) | [llvm/llvm-project](https://github.com/llvm/llvm-project) |
