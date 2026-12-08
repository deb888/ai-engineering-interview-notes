# Free local video generation — Wan 2.2 setup checklist

Prepared 2026-12-09. Start with the 5B model, not the 14B models.

## 1. Check your PC first

- Windows + NVIDIA: open Command Prompt and run `nvidia-smi`. Note the GPU name and memory, e.g. `8192MiB` = 8GB VRAM.
- Or: Task Manager → Performance → GPU → Dedicated GPU memory.
- Keep at least ~25GB free disk for the three model files below plus ComfyUI and outputs.
- More system RAM helps when ComfyUI offloads model parts out of VRAM.

**Which route?**
- **8–12GB VRAM:** Wan2.2-TI2V-5B in ComfyUI. It can fit around 8GB with ComfyUI's native offloading, but expect slow renders — a tested 8GB RTX 3070 Ti took about 11 minutes for a 5-second 1280×704 clip.
- **16–24GB VRAM:** Same 5B model, much more comfortable. Wan's own documented 720p setup targets 24GB; ComfyUI offloading is what lets smaller cards try it.
- **Under 8GB / no NVIDIA GPU:** Don't download this yet — tell Bruce your GPU/RAM and use a smaller model or a cloud option instead.
- **Mac:** Unified memory is not the same as NVIDIA VRAM; tell Bruce the chip and RAM before downloading ~18GB.

## 2. Install ComfyUI

Install/update ComfyUI first, then open **Templates** and search **Wan**. Use the **Wan 2.2 5B** text/image-to-video template. If it is missing, your ComfyUI is out of date.

Official tutorial: https://docs.comfy.org/tutorials/video/wan/wan2_2

## 3. Download only these 3 files

From the Comfy-Org repackaged Wan 2.2 files linked in the official tutorial:

| File | Put it in | Size |
|---|---|---:|
| `wan2.2_ti2v_5B_fp16.safetensors` | `ComfyUI/models/diffusion_models/` | ~10.0GB |
| `wan2.2_vae.safetensors` | `ComfyUI/models/vae/` | ~1.4GB |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | `ComfyUI/models/text_encoders/` | ~6.7GB |

Restart ComfyUI after placing them so it rescans the folders.

## 4. First test clip — keep it small

1. In the template, confirm:
   - Load Diffusion Model = `wan2.2_ti2v_5B_fp16.safetensors`
   - Load CLIP = `umt5_xxl_fp8_e4m3fn_scaled.safetensors`
   - Load VAE = `wan2.2_vae.safetensors`
2. For image-to-video with your face/photo, enable the Load Image node (Ctrl+B in the template) and upload a clear still image. This keeps identity better than text-only, but it is not a guarantee of an identical face in motion.
3. First run: short clip first (about 2 seconds / fewer frames) to prove it works before a full 5-second 720p render.
4. Then try the template default around 1280×704 (or 704×1280 for vertical/Reels) at 24fps.
5. Click Run.

## 5. If it runs out of memory

- Close games/browsers using GPU memory, restart ComfyUI, and retry the short test.
- Reduce frames/length first.
- Do not switch to the 14B models to fix memory — they need far more.
- Send Bruce the exact error + `nvidia-smi` output and he can tune the next step.

## Sources

- ComfyUI official Wan2.2 tutorial: https://docs.comfy.org/tutorials/video/wan/wan2_2
- Tested 8GB ComfyUI run, file sizes and timings: https://www.alexanderharte.com/wan-2-2-comfyui-guide/
