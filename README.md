# Praxiteles Model

![Praxiteles](docs/cover.png)

The segmentation model behind **Praxiteles**, the offline background
remover. A 44-million-parameter lite model that lifts the subject out of
a photograph — people, products, pets, objects — keeping hair and fine
edges, working at 1024×1024.

**Get the app:** [Praxiteles](https://github.com/SimoesCTT/praxiteles-cutout)
**Page:** https://simoesctt.github.io/praxiteles-cutout/

## Model card

| | |
|---|---|
| Task | Dichotomous image segmentation (foreground cutout / background removal) |
| Parameters | 44.4M (lite member of its family; the full model is ~220M) |
| Working size | 1024×1024 input, mask scaled to the photo |
| Weights (app format) | `praxiteles-lite.onnx`, 182,853,554 bytes, SHA-256 `6f1c156e26077b8189dc7592d3e282c015cf5e33364cbb2adb2d2e14d70bf506` |
| Weights (original format) | 177,634,392 bytes, SHA-256 `4417d89795250e698c3cb0ae8df15743810065f646f48a694fdfa7ca052d0815` |
| Licence | MIT License (see LICENSE and ATTRIBUTION.md) |
| Input | RGB photo, resized to 1024×1024, ImageNet mean/std normalisation |
| Output | Single-channel foreground alpha mask |

## Download the weights

The weights are fetched and checksum-verified for you by the app:

```bash
praxiteles setup
```

The direct download link for the weights file, with its provenance, is
in [ATTRIBUTION.md](ATTRIBUTION.md), together with the licence. The
file is 183 MB, which is over the size limit for committing to this
repository, so it is linked rather than mirrored here; the SHA-256
above lets you verify any copy byte for byte.

## Numbers

Published figures for the underlying model (sources in
ATTRIBUTION.md), cited as published:

- About a fifth the parameters of the full-size model of the same
  family, keeping the bilateral-reference design that preserves fine
  structures — hair strands, fur, wires, mesh.
- Third-party measurements: roughly 74 ms per image on an RTX 4090;
  on CPU about 2.3 seconds per image with peak RAM about 4.9 GB
  (two threads, Apple M4), at 1024×1024.

## Use it

The easy way is the **Praxiteles app**: free demo (one image at a time,
3 a day, up to 1024 px); **Praxiteles Pro US$9/month** for batch
folders, full resolution, white/black/colour backgrounds and mask
export. **Subscribe to Praxiteles Pro (US$9/month):** [Stripe checkout](https://buy.stripe.com/00w7sEfL92lH93PfibbbG0A) or [Payhip](https://payhip.com/b/jJzEp). Your monthly unlock code is emailed after payment.

Developers may use the weights under the MIT Licence, including
commercially, keeping the copyright and licence notices.

## Honest limits

- The mask is computed at 1024×1024 and scaled up, so mask detail is
  capped at that level on very large photos.
- One salient foreground is kept; busy group scenes and transparent
  objects (glass, veils) are the hard cases.
- This is a packaging of the upstream model under its licence, not a
  retrain. See ATTRIBUTION.md.

Built and packaged by Americo Simoes (OLYSSIPO). Support: amexsimoes@gmail.com
