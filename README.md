# Steppe — MiniMax H3 Video Tests

Testing the new Steppe latent upscaler, both on its own and combined with a 2D latent upscaler in a two-stage H3 generation workflow.

All videos were generated locally on an RTX 5070 Ti (16 GB VRAM), at 48 fps.

## Video comparisons

| Video | Initial resolution | Upscaling method | Final resolution |
|---|---|---|---|
| [01 — Full Steppe](full_steppe.mp4) | 0.75 MP | Steppe spatial + temporal | 3.15 MP |
| [02 — Temporal Only](steppe_temporal_solo.mp4) | 0.5 MP | Steppe temporal only | 0.53 MP |
| [03 — Temporal + 2D](steppetemporal_latent2d_1.5x.mp4) | 0.5 MP | Steppe temporal + 1.5× latent 2D | 1.20 MP |
| [04 — Temporal 1 MP](lr1megapixel.mp4) | 1 MP | Steppe temporal only | ~1 MP |

Personally, I think the last configuration offers the best balance between visual quality, motion consistency and generation time.

The original videos retain their ComfyUI workflow metadata.

## Original Steppe project

- [GitHub — ComfyUI-Steppe](https://github.com/tensorforger/ComfyUI-Steppe)
- [Hugging Face — Steppe-H3-Video](https://huggingface.co/TensorForger/Steppe-H3-Video)

Credit to TensorForger for developing Steppe.
