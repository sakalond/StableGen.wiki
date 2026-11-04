StableGen is a Blender add-on that generates and textures 3D assets through a [ComfyUI](https://github.com/comfyanonymous/ComfyUI) server. These pages describe how to install, configure and use it.

## Getting started

| Page | Contents |
|---|---|
| [Installation](Installation) | Requirements, installing the add-on, setting up ComfyUI and its models on the ComfyUI setup page, the preferences, and the command-line installer for servers. |
| [Manual installation](Manual-installation) | Downloading ComfyUI custom nodes and models by hand instead of using the setup page or `installer.py`. |
| [Quick start](Quick-start) | Texturing an existing model and generating a mesh with TRELLIS.2 in the StableGen panel. |

## Texturing

| Page | Contents |
|---|---|
| [Architectures and presets](Architectures-and-presets) | Supported model architectures, the built-in presets and saving your own. |
| [Generation modes](Generation-modes) | The texture workflows: Separately, Sequentially, Grid, Refine, Local Edit, Masked Edit and UV Inpaint. |
| [Blending and projection](Blending-and-projection) | How overlapping camera views are weighted and combined, object-relative projection, and the Depth/Part Projection Guard. |
| [Masked Edit](Masked-Edit) | Painting a selection on the model and regenerating only that region. |
| [Cameras](Cameras) | Adding and placing cameras, per-camera resolution, generation order, view prompts and object prompts. |
| [PBR maps](PBR-maps) | Extracting roughness, metallic, normal and other maps, and baking them. |

## Mesh generation and rigging

| Page | Contents |
|---|---|
| [TRELLIS.2 mesh generation](TRELLIS.2-mesh-generation) | Image and prompt to 3D, texture modes, the preview gallery, mesh post-processing, LATO.2 low-poly remeshing, folder batches and third-party licenses. |
| [Rigging and animation](Rigging-and-animation) | SkinTokens auto-rigging and retargeting FBX or BVH animation onto a rig. |

## Output and automation

| Page | Contents |
|---|---|
| [Export](Export) | Baking textures, exporting for game engines, orbit GIF/MP4 renders, Make Solid and 3D printing. |
| [Batch processing and the Scene Queue](Batch-processing-and-the-Scene-Queue) | Queuing scenes, TRELLIS.2 folder batches and DAE/GLB batch texturing. |
| [Output files](Output-files) | Layout of the output directory. |
| [Troubleshooting](Troubleshooting) | Common problems and how to resolve them. |
