With the **TRELLIS.2** architecture, StableGen generates a 3D mesh from an image or a text prompt using Microsoft's [TRELLIS.2](https://github.com/microsoft/TRELLIS.2), through the TRELLIS.2 nodes built into ComfyUI 0.42 and newer. It can then texture the mesh with TRELLIS.2's own texture model or with any diffusion architecture.

Install TRELLIS.2 from the **Models** list of the [ComfyUI setup page](Installation#3-install-models), or with package 8 of `installer.py` on a server (see [Installation](Installation#packages)). It brings Comfy-Org's TRELLIS.2 model files, about 13 GB, and a small StableGen node that sets the voxel budget. StableGen detects TRELLIS.2 by checking the server for ComfyUI's `Trellis2Conditioning` node. On an older ComfyUI, the generate button reads **TRELLIS.2 needs ComfyUI 0.42+**. The ComfyUI-TRELLIS2 custom node that earlier versions used is no longer needed.

For a walkthrough, see [Quick start](Quick-start#generating-a-mesh-with-trellis2).

![Twelve assets generated with TRELLIS.2 and textured with Qwen Image 2.1: an inventor character, a log house, a windmill, a treasure chest, a market stall, a forge, a well, a hay cart, a pine tree, a lamp post, a rune obelisk and a stack of crates](images/trellis/gallery-assets.webp)

## Pipeline

A run has up to four phases:

1. **Input image.** With **Generate From** set to **Prompt** (the default), StableGen first generates an image from the prompt.
2. **Mesh.** TRELLIS.2 removes the background, builds the shape and, in Native mode, the texture. The server-side [post-processing](#post-processing) runs in the same ComfyUI job, followed by LATO.2 when it is the remesh method. StableGen downloads the result as a GLB, imports it and scales it to **Import Scale (BU)**.
3. **Rigging.** Optional. SkinTokens rigs the mesh as a second step on the server; see [Rigging and animation](Rigging-and-animation).
4. **Texturing.** In a diffusion texture mode, StableGen places cameras around the new mesh and runs the selected texturing workflow.

![Three phases of a prompt-to-asset run: the input image generated from the prompt, the untextured TRELLIS.2 mesh, and the mesh textured with Qwen Image 2.1](images/trellis/phases.webp)

## Input

| Setting | Purpose |
|---|---|
| Generate From | **Prompt** (default) generates the input image first. **Image** builds the mesh from **Input Image**; the panel then shows that image, and shows the prompt field only when a diffusion texture mode uses it. |
| Initial Image Architecture | With **Prompt** and the **None** or **Native** texture mode, the architecture used to generate the input image. In diffusion texture modes, the texturing architecture is used. |
| Background Removal | **Auto (BiRefNet)** removes the background; **Skip (Use Alpha)** uses the image's alpha channel. |
| Background Color | Color placed behind transparent areas: **Black**, **Gray** or **White**. |

The prompt and checkpoint for the input image are the normal texturing prompt and checkpoint. Enable **Use separate texture prompt** on the **Texture** page to texture with a different prompt.

![Four input images and the meshes TRELLIS.2 builds from them: a cartoon fox, a panda, a sci-fi ammo crate and a brass automaton in a lace cape. Shapes, folds and the cape's open lattice come through; flat painted details stay for the texture](images/trellis/image-to-3d.webp)

### Preview gallery

With **Generate From** set to **Prompt**, **Preview gallery** (on by default) lets you choose the input image before the mesh is built. StableGen generates **Image count** candidates (1 to 16, default 4) and shows them in the viewport. Click an image to continue with it, or click **Generate More** for another set. **Cancel** or **Esc** stops the run.

The candidates use seeds derived from the main **Seed** setting. With a seed of 0 they are random; otherwise the same seed gives the same candidates. The chosen image's seed is written back to **Seed**.

![The preview gallery: four candidate input images generated from the prompt, numbered, with their seeds, and Generate More and Cancel below](images/trellis/gallery.webp)

## Mesh settings

These are in the **Mesh & Post-Processing** section of the **Mesh** page.

| Setting | Default | Purpose |
|---|---|---|
| Mesh generation resolution | 1024 Cascade | **512**, **1024 Cascade** or **1536 Cascade**. Higher values give more geometric detail and use more time and memory. |
| Sparse voxel budget | 49152 | Token budget for the cascade modes. It needs StableGen's voxel budget node from the TRELLIS.2 install; without it, the cascade runs at its full resolution. |
| Seed | 0 | TRELLIS.2 seed, separate from the image generation seed. |
| Structure guidance / steps | 7.5 / 12 | Sparse structure stage. |
| Shape guidance / steps | 7.5 / 12 | Shape stage. |

The **Precision** and **Attention Backend** settings of earlier versions belonged to the ComfyUI-TRELLIS2 node and are gone with it.

![One input image (a brass automaton in a lace cape) built at each Mesh generation resolution, raw output without post-processing, same seed: 512 (4.2M faces) is noisy and loses the cape's lace; 1024 Cascade (14.7M) is smoother; 1536 Cascade (35.2M) gives a crisp face and the cape's open lattice](images/trellis/resolution.webp)

### Post-processing

| Setting | Default | Purpose |
|---|---|---|
| Post-Processing | On | Enables the options below. |
| Decimation Method | Server-Side QEM | **None (Raw)**, **Server-Side QEM** on the ComfyUI server, or **Collapse Decimate (Local)** in Blender. |
| Decimation Target | 100000 | Target face count. |
| Remesh/Retopo Method | QDC (Server) | **None (Trimesh)**, **QDC (Server)**, **Quadriflow (Local) [Experimental]** or **LATO.2 Low-Poly (Server)**. QDC always decimates to the **Decimation Target** after remeshing. |
| Vertices | 2000 | With LATO.2: the vertex count of the low-poly mesh, 200 to 5000. |
| Solidify Mesh | Off | Removes the hidden interior shells and closes the mesh, as [Make Solid](Export#make-solid) does. Skipped when auto-rigging. |
| Close Bottom Openings | On | With **Solidify Mesh**: treats the underside as closed, so a hollow mesh that is open at the bottom becomes solid with a capped bottom. |

The steps run in this order: QDC remeshing and Server-Side QEM in the same ComfyUI graph as the generation, then LATO.2 on the server, then **Solidify Mesh**, Collapse Decimate and Quadriflow in Blender, with Quadriflow last.

LATO.2 needs the LATO.2 model from the setup page (or package 18) and an NVIDIA GPU on the server. It builds new topology, so it is skipped with the **Native (TRELLIS.2)** texture mode, whose textures would be lost; use **None** or a diffusion texture mode. See [LATO.2 low-poly remesh](#lato2-low-poly-remesh).

![The 1024 Cascade automaton raw (14.7M faces, a dense voxel-stepped surface) and with the default post-processing, server-side decimation to 100k and QDC remesh (97k faces, a clean triangle mesh); the wireframe close-ups show the smoother surface and the fine neck mechanics it gives up](images/trellis/post-processing.webp)

Raise **Mesh Generation Timeout** in the preferences if server-side post-processing times out.

#### Post-processing an existing mesh

**Post-Process Active Mesh**, at the bottom of the **Mesh post-processing** card, applies these settings to the active mesh: one generated earlier, imported, or made by hand. It is also on the **Tools** page as **Mesh post-processing**, under **Mesh & rig utilities**. QDC, Server-Side QEM and LATO.2 need a connected ComfyUI; Solidify Mesh, Collapse Decimate and Quadriflow run in Blender. While it runs, the panel shows its progress, and you can cancel it.

The result replaces the object's mesh in place: the object keeps its transform, modifiers, material slots and shading. UVs, textures and skin weights do not carry over the server steps, so texture the mesh afterwards.

### Import

| Setting | Default | Purpose |
|---|---|---|
| Import Scale (BU) | 2.0 | Size of the imported mesh in Blender units. 0 keeps the original size. |
| Shading | Flat | **Flat**, **Smooth** or **Auto Smooth**. |
| Auto Studio Lighting | On | Adds a three-point light rig. Native texture mode only. |

## Texture modes

**Texture mode** is on the **Texture** page.

| Mode | Behavior |
|---|---|
| None | Shape only. No texture is generated. |
| Native (TRELLIS.2) | TRELLIS.2 generates PBR textures and bakes them to UV maps on the server. Settings: **Texture guidance**, **Texture steps** and **Texture size (px)** (default 4096) in the **Native Textures** section. |
| SDXL, Qwen Image Edit, Qwen Image 2.1 and the other texturing architectures | The mesh is generated without texture, then textured by projection with the selected architecture, using the current texturing settings (workflow, sampling, blending and so on). The menu tags experimental and deprecated architectures; FLUX.1 and FLUX.2 Klein are listed only when deprecated architectures are enabled. |

The TRELLIS.2 presets texture with SDXL or Qwen Image 2.1; the **Mesh only** preset generates geometry only. See [Architectures and presets](Architectures-and-presets#trellis2-pipeline-8).

![The automaton with Texture mode None (shape only) and Native (TRELLIS.2), both with the default post-processing: the native texture paints the brass body, the red neck cables and the cape's lace](images/trellis/texture-modes.webp)

### Camera placement for diffusion texturing

The **Camera Placement** section on the **Cameras** page controls the cameras placed around the generated mesh. The options match [Add Cameras](Cameras#add-cameras); the defaults differ.

| Setting | Default |
|---|---|
| Import Scale (BU) | 2. The generated mesh is scaled so its longest axis is this many Blender units; 0 keeps the original size. |
| Placement Mode | Normal-Weighted |
| Camera Count | 8 (2 to 32) |
| Camera coverage target, Max Cameras (Greedy) | 0.95 and 12, used by Auto (Greedy Coverage) |
| Fan Angle | 90°, used by Fan from Camera |
| Clamp Elevation | Off. When on, avoids extreme top-down and bottom-up views. |
| Auto View Prompts | On |
| Auto Aspect Ratio | Per Camera |
| Occlusion Handling | None (Fast) |
| Exclude Bottom Faces | On |
| Consider Existing Cameras | On |
| Delete Cameras After | Off. When on, the placed cameras are deleted after texturing. |

## LATO.2 low-poly remesh

[LATO.2](https://github.com/LoHhhha/LATO.2) generates new low-poly topology for a dense mesh, 200 to 5000 vertices, on the ComfyUI server through the [ComfyUI-LATO2](https://github.com/sakalond/ComfyUI-LATO2) node. Besides being a remesh method of TRELLIS.2 post-processing, it works on any selected mesh: the **Low-Poly Remesh (LATO.2)** section of the **Tools** page (in the **More** menu while the architecture is TRELLIS.2).

![A well, a treasure chest and a barrel, each split down the middle: the dense TRELLIS.2 mesh on the left and the LATO.2 low-poly version with its edges on the right, from about 990,000 faces to 3,000 to 4,800](images/trellis/lato2-lowpoly.webp)

| Setting | Default | Purpose |
|---|---|---|
| Vertices | 2000 | Vertex count of the low-poly mesh, 200 to 5000. |
| Seed | 42 | LATO.2 samples its vertices and edges, so another seed gives another layout. |
| Hide Source | On | Hide the source object once the result is imported. |

**Remesh Selected** exports the selected meshes, rebuilds them on the server and imports the result as a new object, `<name>_LATO2`, in a collection of the same name, at the source's position and size. TRELLIS.2's inner shells are removed before remeshing. The result is geometry only, without materials, so texture it afterwards.

The topology is fairly clean, but it is generated, not hand-made: thin parts such as slats, blades or cloth edges can fold or crease. If a layout does not suit the mesh, try another seed.

LATO.2 needs the LATO.2 model from the setup page (or package 18 on a server) and an NVIDIA GPU. While the server does not have it, the section says why and offers the fix: **Install it in the ComfyUI setup**, **Restart ComfyUI** when ComfyUI started before LATO.2 was installed, or **Copy the install command** for a server.

## Batch generation from a folder

To generate one asset per image in a folder:

1. Set **Generate From** to **Image**.
2. Click the folder button next to **Input Image** and choose a folder. StableGen counts the `.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`, `.tiff` and `.tif` files in it. Subfolders are not searched.
3. Optionally enable **Name meshes after input files** and **Bake Textures after each model**. **Bake Settings** sets the bake options for the batch.
4. Click **Generate Batch**.

See [Batch processing](Batch-processing-and-the-Scene-Queue#trellis2-folder-batches) for how the results and log are stored.

## Third-party licenses

This section applies only to TRELLIS.2 mesh generation and LATO.2 remeshing. StableGen's texturing pipelines (SDXL, Qwen Image Edit, Qwen Image 2.1, the experimental architectures and the deprecated FLUX architectures) do not use these components.

TRELLIS.2 runs on ComfyUI's own nodes, and LATO.2 through the ComfyUI-LATO2 node. Each component has its own license:

| Component | License | Commercial use permitted |
|---|---|---|
| [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) (Microsoft) | MIT | Yes |
| [TRELLIS.2-4B model weights](https://huggingface.co/microsoft/TRELLIS.2-4B), as [repackaged by Comfy-Org](https://huggingface.co/Comfy-Org/TRELLIS.2) | MIT | Yes |
| [DINOv3](https://github.com/facebookresearch/dinov3) (Meta, image conditioning) | [DINOv3 License](https://ai.meta.com/resources/models-and-libraries/dinov3-license/) | Yes, within the terms of its license |
| [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) (background removal) | MIT | Yes |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) and its TRELLIS.2 nodes | GPL-3.0 | Yes |
| StableGen's TRELLIS.2 voxel budget node | GPL-3.0 | Yes |
| [LATO.2](https://github.com/LoHhhha/LATO.2) code and weights | MIT | Yes |
| [ComfyUI-LATO2](https://github.com/sakalond/ComfyUI-LATO2) | GPL-3.0 | Yes |
| [DINOv2](https://github.com/facebookresearch/dinov2) (used by LATO.2) | Apache 2.0 | Yes |

DINOv3 is not under an open-source license: Meta's DINOv3 License allows commercial use but sets its own conditions, so read it before using TRELLIS.2 commercially.

Earlier versions ran TRELLIS.2 through the ComfyUI-TRELLIS2 custom node, whose native texture mode used NVIDIA's nvdiffrast and nvdiffrec under a non-commercial license. ComfyUI's own TRELLIS.2 nodes use neither, so the **Native (TRELLIS.2)** texture mode no longer carries that restriction.

The license of the texturing model applies as usual. Qwen Image 2.1, which the Qwen TRELLIS.2 presets texture with, and FIBO 2.0 Edit are for non-commercial use only, independently of TRELLIS.2.
