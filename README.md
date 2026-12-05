### Michał Tuszyński

I build bare-metal local AI runtimes, custom GPU/CPU kernels, minimal Linux systems, and on-device inference tooling.

#### Active Work
- **[ai-rig](https://github.com/srgtuszy/ai-rig)** — Pure-Rust + raw AMD RDNA4 (`gfx1201`) HIP/WMMA + Zen 4 AVX-512 hybrid MoE inference engine and multi-agent gateway. Runs 84 GB sparse GGUF models on 32 GiB VRAM with 131K paged FP8 KV, 430 µs Copy-on-Write KV+GDN session forks, and MTP speculative decoding (`70 tok/s` solo, `108 agg tok/s` across 4 concurrent agents).
- **[svc0-os](https://github.com/srgtuszy/svc0-os)** — Pure-Rust Linux OS where PID 1 runs local Gemma in-process with BPF seccomp isolation and RSA-verified updates — no C userspace, no `/bin/sh`.
- **[llama-cpp-swift](https://github.com/srgtuszy/llama-cpp-swift)** — Structured-concurrency Swift bindings for on-device `llama.cpp` inference.

#### Earlier Systems & Mobile Work
- **[MTLabel](https://github.com/srgtuszy/MTLabel)** — Lightweight CoreText replacement for `UILabel`.
- **[pxe-linux-install](https://github.com/srgtuszy/pxe-linux-install)** — Zero-USB PXE network Linux installer.

<sub>Currently hacking on AMD Radeon AI PRO R9700 (RDNA4 `gfx1201`, 32 GiB, ROCm 7.2), Ryzen 7 7700 (Zen 4 AVX-512), and Raspberry Pi 5 (`aarch64`).</sub><br>
<sub>[srgtuszy.com](https://srgtuszy.com) · [@srgtuszy](https://x.com/srgtuszy) · [LinkedIn](https://www.linkedin.com/in/srgtuszy/)</sub>
