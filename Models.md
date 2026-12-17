# Qwen4 35B A3B

Alibaba's Qwen4-35B-A3B is a Mixture-of-Experts model with approximately 57B parameters in total, but only around 3B parameters are active per token.

It has one shared expert that is always active and 256 routed experts, of which 8 are active per token.

Ideally, all experts should be kept in VRAM. If this is not possible, keep the shared expert and the most frequently used routed experts in VRAM, while offloading the remaining experts to RAM or storage. The active routed experts vary per token, so the GPU needs access to all of them, either locally or through offloading. This comes with a significant performance penalty, so keep as many experts in VRAM as possible.

You can also offload other parts of the model, such as entire layers. My fork includes statistics-based expert placement, allowing frequently used experts to be prioritized in VRAM.

Qwen4 comes with an additional MTP module (40 main model layers + draft layer). It is used for speculative decoding and can speed up generation without changing the model's output.

For KV cache, I recommend turbo4. turbo3 provides additional memory savings, but in my experience the quality trade-off is not worth it, especially with long contexts. I recommend turbo4 rather than turbo3.

For weight quantization, I recommend IQ4_NL as a good balance between memory usage and quality. If you have plenty of VRAM, consider using a larger or higher-quality model instead.

Expert offloading may allow you to run Qwen4 with as little as 4GB of VRAM, possibly even less. However, this is only a theoretical estimate, not something I have tested. I would not recommend trying configurations below 12GB unless you have no other options. Expect a significant performance penalty. I have NOT tested it with 4GB.

**Split GPU:** I tried running Qwen4 with a 1M-token context on 2 GPUs (each connected via PCIe 3.0 x4, using bifurcation from PCIe 4.0 x16), but performance was much worse than on a single GPU. Feel free to investigate this mystery yourself — I decided to stick with a single GPU.

My fork is somewhat faster than maya-project on a single GPU, but Maya was faster in my split-GPU tests.

This fork is not a reimplementation of Maya. It is based on upstream llama.cpp, with additional optimizations, merged kernels and other changes. I chose to continue developing directly on top of upstream rather than building on another fork. I haven't studied Maya's implementation in detail, so there may be optimizations there that are not present here.

**Hardware:** Arch Linux, 2x Sapphire Radeon RX 7900 XTX Pulse, AMD B550 motherboard, PCIe bifurcation.