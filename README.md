# Text-to-Video Experiments

## Hardware
- M4 Pro MacBook
- 48 GB RAM

## What I Tried

### 1. LTX-Video (Direct)
Attempted to use LTX-Video directly for text-to-video generation.

### 2. ComfyUI Setup
- Installed ComfyUI
- Downloaded and configured multiple model variants:
  - SDXL Turbo (for testing)
  - Wan 2.2 models (5B and 14B variants)
  - Text encoders (UMT5)
  - VAE models
  - LoRA models for faster generation

### 3. Different Models via ComfyUI
Experimented with various Wan 2.2 configurations:
- wan2.2_ti2v_5B_fp16
- wan2.2_t2v_low_noise_14B_fp8_scaled
- wan2.2_t2v_high_noise_14B_fp8_scaled
- Lightning LoRAs for 4-step generation

## Results

**The only outputs I could generate were low-resolution AI slop.** One issue after another made this not worth the time investment at this stage.

## Conclusion

Text-to-video generation on local hardware (even with 48GB RAM on M4 Pro) is not ready for practical use yet. The technology needs more maturation.

**Will revisit in 3 months** to see if the ecosystem has improved.

## Generated Videos

Sample outputs are available in the `output_videos/` and `output_videos_2b/` directories.