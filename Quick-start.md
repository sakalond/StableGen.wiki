This page walks through two common tasks in the StableGen panel: texturing a model you already have, and generating a new textured mesh with TRELLIS.2. It assumes you have completed [Installation](Installation): ComfyUI is set up on the **ComfyUI setup** page, or runs on a server, and the models you need are installed.

## The StableGen panel

Press **N** in the 3D Viewport and open the **StableGen** tab. The StableGen panel is the default interface. To use the original panel instead, enable **Use Legacy Panel** in the add-on preferences. The first time you open the panel without a ComfyUI, it shows the **ComfyUI setup** page; see [Installation](Installation#2-set-up-comfyui).

<p align="center"><img src="images/quick-start/panel-overview.png" alt="The StableGen panel on the Texture page, with its five areas numbered: header, toolbar, architecture and preset, page tabs and footer"></p>

From top to bottom, the panel contains:

| | Area | Contents |
|---|---|---|
| 1 | Header | A search button (**Ctrl K**) for finding any setting, and a gear button that opens the add-on preferences. |
| 2 | Toolbar | **Add cameras** and **Collect camera prompts**, then **Clone**, **Mirror**, **Auto aspect** and **Display**. |
| 3 | Architecture and Preset | The model family, and a preset menu filtered to that family. Tags mark texturing and asset-generation architectures, experimental and deprecated ones, and what each preset does. Choosing a preset applies it immediately. The buttons beside the menu save, apply or delete presets. When the architecture's models are missing, a line below offers to [install them](Installation#the-install-line-under-architecture). |
| 4 | Page tabs | **Texture**, **Cameras**, **Blending** and **Tools** for texturing. With the TRELLIS.2 architecture, a **Mesh** tab comes first and **Tools** moves to the **More** menu (**•••**). **More** also opens **Scene queue**, **Diagnostics**, **Mesh & rig**, **3D printing** and **Experiments** when they are available, and **ComfyUI setup**. |
| 5 | Footer | A status line, the main generate button, and **Reproject**, **Bake** and **Export**. While a job runs, the footer shows progress bars and a stop button. |

The status line shows the number of views and the target objects, or the reason generation is unavailable, such as **ComfyUI offline**. When the server is offline, a refresh button appears next to the generate button. When StableGen runs ComfyUI itself, the status line shows it starting, with **Start** while it is stopped, and **Log** and **Restart** if it stopped unexpectedly.

If the sidebar is narrow, the panel places settings in a single column. Drag the sidebar's left edge to widen it.

## Texturing an existing model

1. **Prepare the scene.** Add or open a mesh. StableGen textures all visible meshes by default; to texture only some, select them and set **Target objects** to **Selected** in step 5. Apply modifiers and convert curves to meshes first if needed; both commands are on the **Tools** page.

2. **Add cameras.** Select the mesh and click **Add cameras**. The defaults, **Auto (Normal-Weighted)** placement with four cameras, are a reasonable start for simple objects. For a character, raise **Number of Cameras** to six or more: with four, surfaces such as the inside of the legs may not be seen by any camera and stay untextured. With **Review Camera Placement** enabled, the viewport flies through each camera; adjust it if needed and press **Space** to move on. See [Cameras](Cameras) for the other placement modes.

   ![The Add Cameras dialog beside the untextured model, with Placement Mode, Number of Cameras and Review Camera Placement outlined](images/quick-start/add-cameras.webp)

3. **Choose an architecture and preset.** Set **Architecture** to **SDXL**, **Qwen Image Edit** or **Qwen Image 2.1**, depending on the models you installed. Then choose a preset. **Default** and **Characters** are good SDXL starting points; **Qwen Precise** and **Qwen Safe** are the corresponding Qwen Image Edit presets. Hover over a preset for its description. See [Architectures and presets](Architectures-and-presets).

4. **Choose a checkpoint.** On the **Texture** page, under **Texture input**, select a model in **Checkpoint**. If the list is empty, click the refresh button beside it.

5. **Write the prompt.** Describe the surface in **Texture prompt**, for example `weathered bronze statue, green patina`. Leave **Texture workflow** as set by the preset; the presets mostly use **Generate Sequentially** (shown as **Generate** for Qwen). See [Generation modes](Generation-modes).

   ![The Texture page with the steps numbered: 3 architecture and preset, 4 checkpoint, 5 prompt and texture workflow, 6 Generate textures](images/quick-start/texture-page.png)

6. **Generate.** Click **Generate textures**. The footer shows the overall progress and the current step. You can follow the camera images as they arrive on the **Cameras** page.

   ![The Cameras page during generation: three cameras already show their generated images, three are still waiting; the footer shows the current step and the overall progress](images/quick-start/progress.png)

7. **View the result.** Switch the viewport to **Rendered** shading. The projection material is built for Cycles, which StableGen selects as the render engine, so the texture does not appear in Solid or Material Preview shading until you bake it.

   ![The textured courier in Rendered shading, with the generated images shown in the camera frames around it](images/quick-start/result.webp)

8. **Refine or finish.** Change blending settings on the **Blending** page and click **Reproject** to rebuild the material from the same images without generating new ones. To regenerate individual views, select their cameras; the button changes to **Regenerate selected views**. When you are satisfied, click **Bake** to convert the result into ordinary UV textures, then **Export**. See [Export](Export).

Generated files are saved in the output directory. See [Output files](Output-files).

## Generating a mesh with TRELLIS.2

This requires ComfyUI 0.42 or newer and TRELLIS.2 from the **Models** list of the ComfyUI setup page (about 13 GB), plus the models of the texturing architecture you use.

1. **Choose the architecture.** Set **Architecture** to **TRELLIS.2**. The **Mesh** tab appears.

2. **Choose a preset.** Presets tagged **Mesh + texture** generate a mesh and then texture it with the architecture in their second tag, SDXL or Qwen Image 2.1. The **Mesh only** preset produces geometry only. **Default** with the **SDXL** tag is a general starting point; the Qwen Image 2.1 presets need the Qwen Image 2.1 model, which is for non-commercial use only. See [Architectures and presets](Architectures-and-presets#trellis2-pipeline-8).

3. **Provide the input.** On the **Mesh** page, under **Mesh input**, set **Generate mesh from**:
   - **Prompt** (the default): describe the object. StableGen first generates an image from the prompt, then builds the mesh from that image. **Preview gallery**, on by default, generates several candidate images so you can pick one before the mesh is built.
   - **Image**: choose an image in **Input Image**. The mesh follows that image.

   ![The Mesh page with the steps numbered: 1 architecture, 2 preset, 3 Generate mesh from, the prompt and the preview gallery, 6 Generate asset](images/trellis/mesh-page.png)

4. **Check the texture settings.** On the **Texture** page, **Texture mode** selects how the mesh is textured: **None**, **Native (TRELLIS.2)**, or a diffusion architecture. By default the mesh prompt is also used for texturing; enable **Use separate texture prompt** to describe the texture separately.

5. **Optional: PBR maps.** Enable **PBR map extraction** in the **Output & materials** section of the **Texture** page. See [PBR maps](PBR-maps).

6. **Generate.** Click **Generate asset**. StableGen generates the mesh, imports it, places cameras around it and runs the selected texturing workflow.

   With **Preview gallery** on, the candidate images appear in the viewport first. Click the one to build the mesh from.

   ![The preview gallery in the viewport: four candidate images of the courier, with Generate More and Cancel below](images/trellis/gallery.webp)

7. **Refine.** Adjust view prompts and regenerate individual views as for any textured model, or switch to the **Local Edit** workflow to change specific areas. See [Generation modes](Generation-modes#local-edit).

To use the result in a game engine, click **Bake**. Meshes from TRELLIS.2 usually need new UVs: keep **Unwrap Method** at **Smart UV Project**, or use **Cube Project** for very dense meshes. Then click **Export**. See [Export](Export).

See [TRELLIS.2 mesh generation](TRELLIS.2-mesh-generation) for all settings, mesh post-processing and LATO.2 low-poly remeshing, batch generation from a folder of images, and the third-party license terms.
