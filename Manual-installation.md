If you prefer to set up dependencies manually or need to install specific components not covered by the [ComfyUI setup page or `installer.py`](Installation), follow these instructions.
**Estimated time for manual setup:** 15-30 minutes (excluding model download times, which can be significant).

**Prerequisites for manual installation:**
* **Git:** Required for cloning ComfyUI custom nodes. Download from [git-scm.com](https://git-scm.com/).
* **Sufficient Disk Space:** AI models are large. Ensure you have adequate free space (10GB to 50GB+).

**Manual Installation Steps:**

**1. Install Required ComfyUI Custom Nodes**

StableGen requires specific custom nodes for ComfyUI to function correctly, particularly for IPAdapter support.

1.  Open your system's terminal or command prompt.
2.  Navigate to your ComfyUI custom nodes directory:
    ```bash
    cd <YourComfyUIDirectory>/custom_nodes/
    ```
3.  Clone the following repository:
    * **ComfyUI IPAdapter Plus:**
        ```bash
        git clone https://github.com/cubiq/ComfyUI_IPAdapter_plus.git
        ```
4.  **Restart ComfyUI** after installing new custom nodes to ensure they are loaded.

    *(You may find the [ComfyUI Manager](https://github.com/ltdrdata/ComfyUI-Manager) custom node helpful for managing other custom nodes in the future, though it's not a strict requirement for StableGen's core dependencies listed here.)*

**2. Download and Place Required AI Models for StableGen**

These models are essential for StableGen's core features and presets. Download each file and place it into the specified subdirectory within `<YourComfyUIDirectory>/models/`. **Create directories if they do not exist.** Pay close attention to **renaming instructions** where specified, as they are crucial.

* **a) IPAdapter Model (Core Functionality)**
    * **Directory:** `<YourComfyUIDirectory>/models/ipadapter/`
    * **Filename:** `ip-adapter-plus_sdxl_vit-h.safetensors`
    * **Download URL:** [https://huggingface.co/h94/IP-Adapter/resolve/main/sdxl_models/ip-adapter-plus_sdxl_vit-h.safetensors?download=true](https://huggingface.co/h94/IP-Adapter/resolve/main/sdxl_models/ip-adapter-plus_sdxl_vit-h.safetensors?download=true)
    * **License:** Apache 2.0
    * **Size:** ~850 MB

* **b) IPAdapter CLIP Vision Models (Dependencies for IPAdapter)**
    * **Directory:** `<YourComfyUIDirectory>/models/clip_vision/`
    * **File 1:**
        * **Target Filename:** `CLIP-ViT-H-14-laion2B-s32B-b79K.safetensors`
        * **Download URL:** [https://huggingface.co/h94/IP-Adapter/resolve/main/models/image_encoder/model.safetensors](https://huggingface.co/h94/IP-Adapter/resolve/main/models/image_encoder/model.safetensors)
        * **Action:** Download `model.safetensors` and **rename it** to `CLIP-ViT-H-14-laion2B-s32B-b79K.safetensors`.
    * **File 2:**
        * **Target Filename:** `CLIP-ViT-bigG-14-laion2B-39B-b160k.safetensors`
        * **Download URL:** [https://huggingface.co/h94/IP-Adapter/resolve/main/sdxl_models/image_encoder/model.safetensors](https://huggingface.co/h94/IP-Adapter/resolve/main/sdxl_models/image_encoder/model.safetensors)
        * **Action:** Download `model.safetensors` and **rename it** to `CLIP-ViT-bigG-14-laion2B-39B-b160k.safetensors`.
    * **License (for both):** Apache 2.0
    * **Combined Size:** ~6 GB

* **c) SDXL Lighting LoRA (Necessary for Default Presets & Recommended for Speed)**
    * **Directory:** `<YourComfyUIDirectory>/models/loras/`
    * **Filename:** `sdxl_lightning_8step_lora.safetensors`
    * **Download URL:** [https://huggingface.co/ByteDance/SDXL-Lightning/resolve/main/sdxl_lightning_8step_lora.safetensors?download=true](https://huggingface.co/ByteDance/SDXL-Lightning/resolve/main/sdxl_lightning_8step_lora.safetensors?download=true)
    * **License:** OpenRAIL++
    * **Size:** ~400 MB

* **d) ControlNet Model (Depth - Crucial for Presets)**
    * **Directory:** `<YourComfyUIDirectory>/models/controlnet/`
    * **Target Filename:** `controlnet_depth_sdxl.safetensors`
    * **Download URL:** [https://huggingface.co/xinsir/controlnet-depth-sdxl-1.0/resolve/main/diffusion_pytorch_model.safetensors?download=true](https://huggingface.co/xinsir/controlnet-depth-sdxl-1.0/resolve/main/diffusion_pytorch_model.safetensors?download=true)
    * **Action:** Download `diffusion_pytorch_model.safetensors` and **rename it** to `controlnet_depth_sdxl.safetensors`.
    * **License:** Apache 2.0
    * **Size:** ~2.5 GB

**3. (Optional but Recommended) Additional AI Models**

While the models above are core/hardcoded for some presets, StableGen supports more.

* **Other SDXL Lighting & Hyper-SD LoRAs:**
    * Place in: `<YourComfyUIDirectory>/models/loras/`
    * No renaming needed.
    * **SDXL Lightning 4-step:** [Download Link](https://huggingface.co/ByteDance/SDXL-Lightning/resolve/main/sdxl_lightning_4step_lora.safetensors?download=true) (License: OpenRAIL++)
    * **SDXL Lightning 2-step:** [Download Link](https://huggingface.co/ByteDance/SDXL-Lightning/resolve/main/sdxl_lightning_2step_lora.safetensors?download=true) (License: OpenRAIL++)
    * **Hyper-SDXL 8-steps LoRA:** [Download Link](https://huggingface.co/ByteDance/Hyper-SD/resolve/main/Hyper-SDXL-8steps-lora.safetensors?download=true) (License: Unknown)
    * **Hyper-SDXL 4-steps LoRA:** [Download Link](https://huggingface.co/ByteDance/Hyper-SD/resolve/main/Hyper-SDXL-4steps-lora.safetensors?download=true) (License: Unknown)
    * **Hyper-SDXL 1-step LoRA:** [Download Link](https://huggingface.co/ByteDance/Hyper-SD/resolve/main/Hyper-SDXL-1step-lora.safetensors?download=true) (License: Unknown)

* **Other ControlNet Models:**
    * Place in: `<YourComfyUIDirectory>/models/controlnet/`
    * **Depth (alternative variant):**
        * Filename: `diffusion_pytorch_model.fp16.safetensors` (No rename needed)
        * URL: [https://huggingface.co/diffusers/controlnet-depth-sdxl-1.0/resolve/main/diffusion_pytorch_model.fp16.safetensors?download=true](https://huggingface.co/diffusers/controlnet-depth-sdxl-1.0/resolve/main/diffusion_pytorch_model.fp16.safetensors?download=true)
        * License: OpenRAIL++
        * Size: ~2.5 GB
    * **Union (Depth/Normal/Canny):**
        * Target Filename: `sdxl_promax.safetensors`
        * URL: [https://huggingface.co/brad-twinkl/controlnet-union-sdxl-1.0-promax/resolve/main/diffusion_pytorch_model.safetensors?download=true](https://huggingface.co/brad-twinkl/controlnet-union-sdxl-1.0-promax/resolve/main/diffusion_pytorch_model.safetensors?download=true)
        * Action: Download and **rename** to `sdxl_promax.safetensors`.
        * License: Apache 2.0
        * Size: ~2.5 GB

**4. Download a Base SDXL Model**

You need at least one main SDXL checkpoint. These are large and are user's choice.

* **Recommended Placement:** `<YourComfyUIDirectory>/models/checkpoints/`
* **Recommended Model (Used throughout development):**
    * **RealVisXL V5.0 (fp16):**
        * URL: [https://huggingface.co/SG161222/RealVisXL_V5.0/resolve/main/RealVisXL_V5.0_fp16.safetensors?download=true](https://huggingface.co/SG161222/RealVisXL_V5.0/resolve/main/RealVisXL_V5.0_fp16.safetensors?download=true)
        * License: OpenRAIL++
        * Size: ~7 GB
* **Alternative: Standard SDXL Base:**
    * **SDXL Base 1.0:**
        * URL: [https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/resolve/main/sd_xl_base_1.0.safetensors?download=true](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/resolve/main/sd_xl_base_1.0.safetensors?download=true)
        * License: OpenRAIL++
        * Size: ~7 GB
* *Note: StableGen supports any SDXL-based model.*

**5. (Optional) Qwen Image Edit Setup**

Qwen Image Edit 2509 textures and refines models with the Qwen workflows. These components are large and require the ComfyUI GGUF loader.

* **a) Install the ComfyUI GGUF Loader (Custom Node)**
    1. Navigate to your ComfyUI custom nodes directory:
        ```bash
        cd <YourComfyUIDirectory>/custom_nodes/
        ```
    2. Clone the GGUF loader repository:
        ```bash
        git clone https://github.com/city96/ComfyUI-GGUF.git
        ```
    3. Restart ComfyUI to load the new node.

* **b) Download the Qwen Image Edit UNet (GGUF)**
    * **Directory:** `<YourComfyUIDirectory>/models/unet/`
    * **Filename:** `Qwen-Image-Edit-2509-Q3_K_M.gguf`
    * **Download URL:** [https://huggingface.co/QuantStack/Qwen-Image-Edit-2509-GGUF/resolve/main/Qwen-Image-Edit-2509-Q3_K_M.gguf?download=true](https://huggingface.co/QuantStack/Qwen-Image-Edit-2509-GGUF/resolve/main/Qwen-Image-Edit-2509-Q3_K_M.gguf?download=true)
    * **License:** Apache 2.0
    * **Size:** ~9.5 GB

* **c) Download the Qwen Image VAE**
    * **Directory:** `<YourComfyUIDirectory>/models/vae/`
    * **Filename:** `qwen_image_vae.safetensors`
    * **Download URL:** [https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/resolve/main/split_files/vae/qwen_image_vae.safetensors?download=true](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/resolve/main/split_files/vae/qwen_image_vae.safetensors?download=true)
    * **License:** Apache 2.0
    * **Size:** ~254 MB

* **d) Download the Qwen Text Encoder (FP8)**
    * **Directory:** `<YourComfyUIDirectory>/models/clip/`
    * **Filename:** `qwen_2.5_vl_7b_fp8_scaled.safetensors`
    * **Download URL:** [https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/resolve/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors?download=true](https://huggingface.co/Comfy-Org/Qwen-Image_ComfyUI/resolve/main/split_files/text_encoders/qwen_2.5_vl_7b_fp8_scaled.safetensors?download=true)
    * **License:** Apache 2.0
    * **Size:** ~9.2 GB

* **e) Install the Core Qwen Lightning LoRA (Required for StableGen Presets)**
    * **Directory:** `<YourComfyUIDirectory>/models/loras/`
    * **Filename:** `Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors`
    * **Download URL:** [https://huggingface.co/lightx2v/Qwen-Image-Lightning/resolve/main/Qwen-Image-Edit-2509/Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors?download=true](https://huggingface.co/lightx2v/Qwen-Image-Lightning/resolve/main/Qwen-Image-Edit-2509/Qwen-Image-Edit-2509-Lightning-4steps-V1.0-bf16.safetensors?download=true)
    * **License:** Apache 2.0
    * **Size:** ~850 MB

* **f) (Optional) Additional Qwen Lightning LoRAs**
    * **Directory:** `<YourComfyUIDirectory>/models/loras/`
    * **Qwen Image Edit Lightning 8-Step (bf16):** [https://huggingface.co/lightx2v/Qwen-Image-Lightning/resolve/main/Qwen-Image-Edit-2509/Qwen-Image-Edit-2509-Lightning-8steps-V1.0-bf16.safetensors?download=true](https://huggingface.co/lightx2v/Qwen-Image-Lightning/resolve/main/Qwen-Image-Edit-2509/Qwen-Image-Edit-2509-Lightning-8steps-V1.0-bf16.safetensors?download=true)
    * **Qwen Image Lightning 4-Step (bf16):** [https://huggingface.co/lightx2v/Qwen-Image-Lightning/resolve/main/Qwen-Image-Lightning-4steps-V1.0-bf16.safetensors?download=true](https://huggingface.co/lightx2v/Qwen-Image-Lightning/resolve/main/Qwen-Image-Lightning-4steps-V1.0-bf16.safetensors?download=true)
    * Each LoRA is licensed under Apache 2.0 and is approximately 850 MB.

**6. (Optional) Nunchaku Qwen Setup**

For users with NVIDIA GPUs on Linux or Windows (WSL2 recommended for best performance, though native Windows support is improving), Nunchaku offers a highly optimized inference engine for Qwen models.

* **a) Install Required Custom Nodes**
    1. Navigate to your ComfyUI custom nodes directory:
        ```bash
        cd <YourComfyUIDirectory>/custom_nodes/
        ```
    2. Clone the Nunchaku repository:
        ```bash
        git clone https://github.com/nunchaku-tech/ComfyUI-nunchaku.git
        ```
    3. Clone the Qwen Image LoRA Loader repository:
        ```bash
        git clone https://github.com/ussoewwin/ComfyUI-QwenImageLoraLoader.git
        ```
    4. Install the Nunchaku engine. It is not the PyPI package named `nunchaku` (an unrelated project): it ships as wheels built for each Python, PyTorch and platform. Run the `install_wheel.json` example workflow from ComfyUI-nunchaku, which picks the matching wheel, or let `installer.py` package 7 do it.
    5. Restart ComfyUI.

* **b) Download the Nunchaku Quantized Model**
    * **Directory:** `<YourComfyUIDirectory>/models/diffusion_models/`
    * **Filename:** `svdq-int4_r128-qwen-image-edit-2509-lightning-4steps-251115.safetensors`
    * **Download URL:** [https://huggingface.co/nunchaku-tech/nunchaku-qwen-image-edit-2509/resolve/main/lightning-251115/svdq-int4_r128-qwen-image-edit-2509-lightning-4steps-251115.safetensors?download=true](https://huggingface.co/nunchaku-tech/nunchaku-qwen-image-edit-2509/resolve/main/lightning-251115/svdq-int4_r128-qwen-image-edit-2509-lightning-4steps-251115.safetensors?download=true)
    * **License:** Apache 2.0
    * **Size:** ~12.7 GB

**7. (Optional) TRELLIS.2 - Image/Text to 3D Setup**

Generate 3D meshes from a single image or text prompt. TRELLIS.2 runs on ComfyUI's own TRELLIS.2 nodes, so it needs **ComfyUI 0.42 or newer** and no TRELLIS.2 custom node. StableGen expects these file names.

> [!NOTE]
> Earlier versions of StableGen used the `ComfyUI-TRELLIS2` custom node and its separate Python environments. They are no longer used; you can delete `ComfyUI-TRELLIS2` (and `ComfyUI-Geometrypack`, if an older version left it) from your `custom_nodes/` directory.

* **a) Model files** from Comfy-Org's repositories, keeping their folder names under `<YourComfyUIDirectory>/models/`:
    * From [Comfy-Org/TRELLIS.2](https://huggingface.co/Comfy-Org/TRELLIS.2):
        * `diffusion_models/trellis_2_bf16.safetensors` (~9.6 GB)
        * `vae/trellis_2_shape_vae_bf16.safetensors` (~1.0 GB)
        * `vae/trellis_2_texture_vae_bf16.safetensors` (~0.9 GB)
        * `clip_vision/dino_v3_vit_l.safetensors` (~1.1 GB), the DINOv3 image encoder
    * From [Comfy-Org/BiRefNet](https://huggingface.co/Comfy-Org/BiRefNet):
        * `background_removal/birefnet.safetensors` (~0.4 GB)
* **b) StableGen's voxel budget node.** ComfyUI's native cascade upsampling has no voxel budget yet, so StableGen adds a small node, `custom_nodes/ComfyUI-StableGen-TRELLIS2`, that limits it the way the original TRELLIS.2 pipeline does (**Sparse voxel budget** in StableGen). `installer.py` writes it as part of package 8; with the model files already in place, it only adds the node. Without it, the cascade resolutions run without a budget and **Sparse voxel budget** has no effect.
* **c) Restart ComfyUI.**
* **License:** TRELLIS.2 and BiRefNet MIT; DINOv3 under Meta's [DINOv3 License](https://ai.meta.com/resources/models-and-libraries/dinov3-license/); the voxel budget node GPL-3.0. See [TRELLIS.2 third-party licenses](TRELLIS.2-mesh-generation#third-party-licenses).
* **Total download size:** ~13.1 GB

**8. (Optional) PBR Decomposition - Marigold IID Setup**

Decompose color textures into PBR material maps (roughness, metallic, normal, height, albedo). Models auto-download on first use.

* **a) Install the ComfyUI-Marigold Custom Node**
    1.  Navigate to your ComfyUI custom nodes directory:
        ```bash
        cd <YourComfyUIDirectory>/custom_nodes/
        ```
    2.  Clone the repository:
        ```bash
        git clone https://github.com/kijai/ComfyUI-Marigold.git
        ```
    3.  Install its dependencies:
        ```bash
        cd ComfyUI-Marigold
        pip install -r requirements.txt
        pip install "diffusers>=0.28"
        ```
    4.  **(Windows only)** Install triton:
        ```bash
        pip install triton-windows
        ```
    5.  **Restart ComfyUI.**
    * **License:** GPL-3.0
    * **Size:** ~0.01 GB (models auto-download on first use, ~2 GB each)

**9. (Optional) PBR Decomposition - StableDelight Setup**

Adds a specular-free albedo extraction option for PBR decomposition. **Requires Marigold IID (step 8) to also be installed.**

* **a) Install the ComfyUI_StableDelight_ll Custom Node**
    1.  Navigate to your ComfyUI custom nodes directory:
        ```bash
        cd <YourComfyUIDirectory>/custom_nodes/
        ```
    2.  Clone the repository:
        ```bash
        git clone https://github.com/lldacing/ComfyUI_StableDelight_ll.git
        ```
    3.  **Restart ComfyUI.**
    * **License:** Apache 2.0

* **b) Download the StableDelight Model**
    * **Directory:** `<YourComfyUIDirectory>/models/diffusers/Stable-X--yoso-delight-v0-4-base`
    * **Source:** [https://huggingface.co/Stable-X/yoso-delight-v0-4-base](https://huggingface.co/Stable-X/yoso-delight-v0-4-base)
    * You can download the full repo or use:
        ```bash
        pip install huggingface_hub
        python -c "from huggingface_hub import snapshot_download; snapshot_download('Stable-X/yoso-delight-v0-4-base', local_dir='<YourComfyUIDirectory>/models/diffusers/Stable-X--yoso-delight-v0-4-base')"
        ```
    * **License:** Apache 2.0
    * **Size:** ~3.3 GB

**10. (Optional) PBR Decomposition - Marigold V2 Setup**

Marigold V2 estimates albedo and normal maps with LoRAs on Qwen Image Edit 2509. It uses ComfyUI core nodes (ComfyUI from September 2026 or newer); roughness and metallic still come from the Marigold IID node (section 8).

* Download from the [Comfy-Org/marigold-v2-0](https://huggingface.co/Comfy-Org/marigold-v2-0) repository, keeping its folder layout under `<YourComfyUIDirectory>/models/`:
    * `diffusion_models/qwen_image_edit_2509_int8_convrot.safetensors` (~19.5 GB)
    * `loras/marigold_v2_albedo.safetensors` and `loras/marigold_v2_normals.safetensors` (~1.6 GB each)
    * `vae/marigold_v2_albedo_vae.safetensors` and `vae/marigold_v2_normals_vae.safetensors`
    * `embeddings/marigold_v2_albedo_conditioning.safetensors` and `embeddings/marigold_v2_normals_conditioning.safetensors`
* **License:** Apache 2.0
* **Total download size:** ~23.3 GB

**11. (Optional) Qwen Image 2.1 Setup**

Qwen Image 2.1 uses ComfyUI core nodes (ComfyUI from September 2026 or newer). StableGen expects the text encoder and VAE under these exact file names.

* **a) Diffusion model:** `qwen_image_2.1_int8_convrot.safetensors` in `<YourComfyUIDirectory>/models/diffusion_models/` (~7.3 GB)
* **b) Text encoder:** `qwen3vl_8b_w4a8.safetensors` in `<YourComfyUIDirectory>/models/text_encoders/` (~6.3 GB)
* **c) VAE:** `qwen_image_2.1_vae_bf16.safetensors` in `<YourComfyUIDirectory>/models/vae/` (~0.7 GB)
* All three are in the [Comfy-Org/Qwen-Image-2.1](https://huggingface.co/Comfy-Org/Qwen-Image-2.1) repository, in the folders of the same names.
* **License:** [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), non-commercial use only (research or evaluation).

**12. (Optional) SkinTokens Auto-Rigging Setup**

* **a) Install the custom node**
    ```bash
    cd <YourComfyUIDirectory>/custom_nodes/
    git clone https://github.com/sakalond/ComfyUI-StableGen-SkinTokens.git
    ```
* **b) Build the SkinTokens runtime** with ComfyUI's Python, from inside the cloned folder. It creates a separate environment (`vendor/skintokens_env`) with its own PyTorch and downloads the checkpoints (~1.6 GB), so ComfyUI's Python is not changed:
    ```bash
    python install_skintokens.py --target managed
    ```
    `python doctor_skintokens.py` reports the runtime's state.
* **c) Restart ComfyUI.**
* **License:** GPL-3.0 (node); [SkinTokens](https://github.com/VAST-AI-Research/SkinTokens) code and [weights](https://huggingface.co/VAST-AI/SkinTokens) MIT
* **Size:** ~9 GB including the environment

**13. (Optional) Qwen Image 2.1 Turbo Setup (Experimental)**

Qwen Image 2.1 Turbo is the few-step variant of Qwen Image 2.1 and uses the same text encoder and VAE (section 11). It uses ComfyUI core nodes.

* **a) Diffusion model:** `qwen_image_2.1_turbo_int8_convrot.safetensors` in `<YourComfyUIDirectory>/models/diffusion_models/` (~6.9 GB)
* **b) Text encoder and VAE:** `qwen3vl_8b_w4a8.safetensors` in `models/text_encoders/` and `qwen_image_2.1_vae_bf16.safetensors` in `models/vae/`, as for Qwen Image 2.1 (~7.0 GB, skip them if you already have them)
* All files are in the [Comfy-Org/Qwen-Image-2.1](https://huggingface.co/Comfy-Org/Qwen-Image-2.1) repository, in the folders of the same names.
* **License:** [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), non-commercial use only (research or evaluation).
* **Total download size:** ~13.9 GB (~6.9 GB with Qwen Image 2.1 already installed)

**14. (Optional) MOSS Image Setup (Experimental)**

MOSS Image uses ComfyUI core nodes from ComfyUI 0.42 on; its color/depth control adapter needs ComfyUI 0.42.3 or newer. StableGen expects these file names.

* **a) Diffusion model:** `moss_image_sft_int8_convrot.safetensors` in `<YourComfyUIDirectory>/models/diffusion_models/` (~5.2 GB)
* **b) Text encoder:** `qwen3.5_9b_int8_convrot.safetensors` in `<YourComfyUIDirectory>/models/text_encoders/` (~9.3 GB)
* **c) VAE:** `flux2-vae_small.safetensors` in `<YourComfyUIDirectory>/models/vae/` (~0.2 GB)
* **d) Color/depth control adapter:** `moss_image_color_depth_control.safetensors` in `<YourComfyUIDirectory>/models/loras/` (~0.3 GB)
* All four are in the [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image) repository, in the folders of the same names.
* **License:** Apache 2.0
* **Total download size:** ~15.0 GB

**15. (Optional) FIBO 2.0 Edit Setup (Experimental)**

Bria FIBO 2.0 Edit uses ComfyUI core nodes and needs a ComfyUI build with native FIBO 2.0 support (the master branch since October 2026). StableGen expects these file names.

* **a) Diffusion model:** `fibo2_edit_turbo_int8_convrot.safetensors` in `<YourComfyUIDirectory>/models/diffusion_models/` (~8.0 GB)
* **b) Text encoder:** `qwen3vl_4b_int8_convrot.safetensors` in `<YourComfyUIDirectory>/models/text_encoders/` (~4.6 GB)
* **c) VAE:** `flux2-vae.safetensors` in `<YourComfyUIDirectory>/models/vae/` (~0.3 GB)
* All three are in the [Comfy-Org/Fibo-2.0](https://huggingface.co/Comfy-Org/Fibo-2.0) repository, in the folders of the same names.
* **License:** [CC BY-NC 4.0](https://huggingface.co/briaai/Fibo-2.0-edit-turbo), non-commercial use only; commercial use needs an agreement with Bria.
* **Total download size:** ~13.0 GB

**16. (Optional) LATO.2 Low-Poly Remesh Setup**

[LATO.2](https://github.com/LoHhhha/LATO.2) rebuilds a dense mesh with generated low-poly topology, used by StableGen's [LATO.2 low-poly remesh](TRELLIS.2-mesh-generation#lato2-low-poly-remesh). It runs through the [ComfyUI-LATO2](https://github.com/sakalond/ComfyUI-LATO2) custom node in a Python environment of its own, and needs an NVIDIA GPU with CUDA.

* **a) Install the custom node** at the tested commit:
    ```bash
    cd <YourComfyUIDirectory>/custom_nodes/
    git clone https://github.com/sakalond/ComfyUI-LATO2.git
    cd ComfyUI-LATO2
    git checkout b9056ca27e6dbdfe546de4700f98afe8c1e7bcf5
    ```
* **b) Set up LATO.2** from inside the cloned folder, with Python 3.10 or newer (ComfyUI's Python works):
    ```bash
    python install_lato2.py
    ```
    It builds LATO.2's environment (`envs/lato2`: Python 3.12 with PyTorch 2.8 for CUDA 12.8) with [uv](https://docs.astral.sh/uv/), which it installs with pip if it is missing, and downloads LATO.2's weights (~3.4 GB) and DINOv2 (~1.1 GB) into `<YourComfyUIDirectory>/models/lato2`. Apart from uv, the Python that runs the script is not changed.
* **c) Restart ComfyUI.** The node pack's **LATO.2 Setup Check** node (category `3d/LATO.2`) reports whether the setup is complete.
* **License:** GPL-3.0 (node); LATO.2 code and weights MIT; DINOv2 Apache 2.0
* **Size:** ~12 GB including the environment
