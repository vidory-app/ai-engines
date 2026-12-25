# Vidory AI engines

Unmodified copies of the open-source programs that [Vidory](https://github.com/vidory-app/vidory) downloads the first
time you use AI subtitles or AI translation. They are mirrored here so the app keeps working even if an upstream
build is removed. Vidory checks every file against the SHA-256 below before using it, and falls back to the upstream
address if this copy is unavailable.

| Release | File | Upstream | License | SHA-256 |
|---|---|---|---|---|
| `whisper.cpp-b5907` | `whisper-bin-x64.zip` | [ggml-org/whisper.cpp b5907](https://github.com/ggml-org/whisper.cpp/releases/tag/b5907) | MIT | `ecca07b277d943e9b9f4712856a144b857271a6b333104e511e1988e80db582b` |
| `whisper.cpp-b5907` | `whisper-bin-win-cuda-12.4.0-x64.zip` | [ggml-org/whisper.cpp b5907](https://github.com/ggml-org/whisper.cpp/releases/tag/b5907) | MIT; the NVIDIA CUDA runtime files inside (`cudart64_12.dll`, `cublas64_12.dll`, `cublasLt64_12.dll`) are under the [NVIDIA CUDA EULA](https://docs.nvidia.com/cuda/eula/) | `34f872ce724ca1ff0a4afca481853e5ee74250f8cb22153e499f953562846039` |
| `llama.cpp-b13604` | `llama-b13604-bin-win-vulkan-x64.zip` | [ggml-org/llama.cpp b13604](https://github.com/ggml-org/llama.cpp/releases/tag/b13604) | MIT (the archive also contains `LICENSE-LLVM-OpenMP`) | `9abf9b95fa803fb9f8a716b9460283511e4ac590310b72685f8b80932af94e27` |

License texts: [LICENSE-whisper.cpp](LICENSE-whisper.cpp), [LICENSE-llama.cpp](LICENSE-llama.cpp).

Speech and translation models are downloaded from Hugging Face at pinned revisions and are not mirrored here.
