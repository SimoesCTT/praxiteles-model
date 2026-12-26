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
- ONNX export fetched by `praxiteles setup`: the rembg project's export
  of the same weights (rembg is MIT, Copyright (c) 2020 Daniel Gatis),
  `BiRefNet-general-bb_swin_v1_tiny-epoch_232.onnx`, 224,005,088 bytes,
  SHA-256 `5600024376f572a557870a5eb0afb1e5961636bef4e1e22132025467d0f03333`,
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
