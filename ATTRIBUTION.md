# Attribution

Praxiteles is built on **BiRefNet_lite** — the lite general-use model of
BiRefNet (Bilateral Reference for High-Resolution Dichotomous Image
Segmentation) by Peng Zheng, Dehong Gao, Deng-Ping Fan, Li Liu, Jorma
Laaksonen, Wanli Ouyang and Nicu Sebe (CAAI AIR 2024).

- Upstream code: https://github.com/ZhengPeng7/BiRefNet
- Upstream weights: https://huggingface.co/ZhengPeng7/BiRefNet_lite
  (`model.safetensors`, 177,634,392 bytes, SHA-256
  `4417d89795250e698c3cb0ae8df15743810065f646f48a694fdfa7ca052d0815`)
- Licence: MIT License, Copyright (c) 2024 ZhengPeng — full text in
  `LICENSE-MODEL.md`. The author states the released weights may be
  used commercially under MIT.
- Backbone: Swin Transformer (Microsoft, MIT), Copyright (c) 2021
  Microsoft.
- ONNX export fetched by `praxiteles setup`: a CPU-optimised export of
  the same weights (derived from the rembg project's export; rembg is
  MIT, Copyright (c) 2020 Daniel Gatis), published by strangelab at
  https://huggingface.co/strangelab/BiRefNet-lite-rembg-ONNX-CPU —
  `birefnet-general-lite.onnx`, 182,853,554 bytes, SHA-256
  `6f1c156e26077b8189dc7592d3e282c015cf5e33364cbb2adb2d2e14d70bf506`.
  Its publisher measured peak CPU RAM falling from 9.07 GB (stock
  export) to 4.87 GB, with masks matching stock to within one alpha
  level on their 18-photo test. The stock export is
  `BiRefNet-general-bb_swin_v1_tiny-epoch_232.onnx` (224,005,088 bytes)
  from https://github.com/danielgatis/rembg/releases/download/v0.0.0/BiRefNet-general-bb_swin_v1_tiny-epoch_232.onnx
- Inference runtime fetched by `setup`: ONNX Runtime 1.31.0
  (Microsoft, MIT), https://github.com/microsoft/onnxruntime

Benchmark and size figures quoted for Praxiteles are the model
publisher's and third-party published measurements, cited as published:
44.4M parameters and 177.6 MB safetensors weights for the lite model,
~220M parameters for the full model, 1024×1024 working size.

Praxiteles branding, the Rust CLI, packaging and store copy are by
Americo Simoes (OLYSSIPO). This is a packaging of the upstream model
under its licence, not a retrain.
