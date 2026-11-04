When something fails, check these places first:

- **Blender's system console.** On Windows, open it with **Window > Toggle System Console**; on Linux and macOS, start Blender from a terminal. StableGen prefixes its messages with `[StableGen]`.
- **The ComfyUI console or log.** Errors about missing nodes, missing models or memory appear here. When StableGen runs ComfyUI itself, ComfyUI's output goes to a log: open it with **Show log** on the **ComfyUI setup** page, or **Log** in the panel footer after a crash.

## The StableGen tab is missing

Check that the add-on is installed and enabled under **Edit > Preferences > Add-ons**, then press **N** in the 3D Viewport and look for the **StableGen** tab. If you prefer the original interface, enable **Use Legacy Panel** in the add-on preferences.

## The generate button is disabled

The button, or the status line above it in the StableGen panel, states the reason.

![The panel footer while ComfyUI is offline: (1) the status line names the problem and the server address, the generate button is disabled, and (2) the refresh button checks the server again](images/troubleshooting/offline.png)

| Message | Fix |
|---|---|
| Output Path Invalid | Set **Output Directory** in the preferences to a folder that exists. |
| Server Address Missing | Set **Server Address** in the preferences. |
| ComfyUI offline | Start ComfyUI, check **Server Address**, then click the refresh button next to the generate button. |
| Starting ComfyUI… | StableGen is starting the ComfyUI it runs; the status line counts the seconds. Wait until it connects. |
| ComfyUI stopped | The ComfyUI that StableGen runs is not running. Click **Start** on the status line. |
| ComfyUI stopped unexpectedly | See [ComfyUI stopped unexpectedly](#comfyui-stopped-unexpectedly). |
| Enable online access in preferences | Enable **Edit > Preferences > System > Network > Allow Online Access**. See [Installation](Installation#allow-online-access). |
| Model Directory Empty | No model for the selected architecture was found on the server. See [A model isn't installed](#a-model-isnt-installed) and [Models are missing](#models-are-missing). |
| TRELLIS.2 needs ComfyUI 0.42+ | The server has no native TRELLIS.2 nodes. See [TRELLIS.2 needs ComfyUI 0.42 or newer](#trellis2-needs-comfyui-042-or-newer). |
| Select an image first | Choose an **Input Image** for TRELLIS.2, or switch **Generate From** to **Prompt**. |

While the StableGen tab is open, the add-on checks the server every 10 seconds, so the status updates shortly after ComfyUI starts or stops. The refresh button checks immediately and also reloads the model lists.

## Connection problems

- Confirm that ComfyUI is running and that you can open its web interface at the configured address.
- For a server on another machine, start ComfyUI with `--listen` and allow the port through the firewall. See [Using a remote ComfyUI server](Installation#using-a-remote-comfyui-server).
- On slow connections or busy servers, raise the timeouts under **Advanced Preferences**. **Generation Heartbeat** only decides how long StableGen waits for progress messages before checking the ComfyUI queue; it does not cancel a generation.

## ComfyUI stopped unexpectedly

When the ComfyUI that StableGen runs exits on its own, the status on the setup page reads **Stopped unexpectedly** and the footer reads **ComfyUI stopped unexpectedly**. Click **Show log** on the setup page, or **Log** in the footer, to see why. Common causes are running out of memory (see [below](#comfyui-crashes-or-hangs-while-loading-a-model)), another program on the port, or a custom node that fails to load. Then click **Restart**. StableGen does not restart a crashed ComfyUI by itself.

**Not answering** means ComfyUI is running but does not respond. Click **Stop**, then **Start**.

A ComfyUI that StableGen did not start, for example one you started yourself before Blender, is never stopped or restarted by StableGen: **Stop** only disconnects from it. After an install that adds custom nodes, restart it yourself so that it loads them; the setup page reminds you.

## A model isn't installed

When the selected architecture's models are missing, the line under **Architecture** says so:

- ***Model* isn't installed**: click **Install** on that line, or install the model from the **Models** list of the **ComfyUI setup** page. See [Installation](Installation#3-install-models).
- ***Model* isn't on your ComfyUI**: a ComfyUI on this computer that StableGen does not manage yet. **Set up** switches to **Use my ComfyUI folder** for it, so StableGen can install the model.
- ***Model* isn't on the server**: **Copy command** copies the `installer.py` command. Run it on the server and restart ComfyUI there.

If an install fails, the **Models** card shows the error with **Show log**. Click **Install** or **Finish** again: finished files are kept and interrupted downloads resume.

## Models are missing

The **Checkpoint** list is read from different ComfyUI folders depending on the architecture:

| Architecture | Folder |
|---|---|
| SDXL | `models/checkpoints` |
| Qwen Image Edit | `models/diffusion_models` (and `models/unet` for GGUF files) |
| Qwen Image 2.1, Qwen Image 2.1 Turbo, MOSS Image, FIBO 2.0 Edit | `models/diffusion_models`, filtered by file name (for example `qwen_image_2.1_turbo`, `moss_image`, `fibo`) |

After adding models, click the refresh button next to **Checkpoint**. If ComfyUI refuses a generation because of a missing model, StableGen shows ComfyUI's reason, usually a ControlNet or LoRA file the preset expects. Install the model from the setup page, run `installer.py` with the matching package, or check the file names in [Manual installation](Manual-installation). Restart ComfyUI after adding custom nodes.

If a ControlNet unit uses the wrong model type, review **ControlNet Model Assignments** in the preferences.

## Nodes are not detected

StableGen looks for specific nodes on the server: ComfyUI's own `Trellis2Conditioning` for TRELLIS.2, `MarigoldModelLoader` and `LoadStableDelightModel` for PBR extraction, `StableGenSkinTokensAutoRig` for auto-rigging and `LATO2Remesh` for LATO.2. If they are missing:

1. Install the matching entry from the **Models** list of the setup page, or run `installer.py` with package 8 (TRELLIS.2), packages 9 and 10 (PBR), package 14 (SkinTokens auto-rigging) or package 18 (LATO.2).
2. Restart ComfyUI and check its log or console for errors while it loads the custom nodes. `python installer.py <path to ComfyUI> --verify` starts ComfyUI in the background and lists the nodes it does not register and the StableGen custom nodes that failed to import.
3. Click the refresh button in the StableGen panel.

## LATO.2 is installed but not found

ComfyUI loads custom nodes only when it starts. After installing LATO.2, StableGen restarts the ComfyUI it started. If ComfyUI is still the one that was running before the install, the **Low-Poly Remesh (LATO.2)** section on the **Tools** page says so: click **Restart ComfyUI**. A ComfyUI that StableGen did not start must be restarted by you; then click **Check again**.

## TRELLIS.2 needs ComfyUI 0.42 or newer

TRELLIS.2 runs on the TRELLIS.2 nodes built into ComfyUI 0.42 and newer. On an older ComfyUI, the generate button reads **TRELLIS.2 needs ComfyUI 0.42+**, and the TRELLIS.2 row on the setup page reads **Needs a newer ComfyUI**. Update ComfyUI, then install TRELLIS.2 from the setup page or with package 8. StableGen's own ComfyUI offers **Update** on the setup page when a newer StableGen uses a newer ComfyUI release.

The ComfyUI-TRELLIS2 custom node that earlier versions used is no longer needed, and its environment errors after ComfyUI updates, such as `No module named 'comfy_aimdo.storage'`, no longer affect StableGen. You can delete `custom_nodes/ComfyUI-TRELLIS2`. The installer's `--repair` and `--check` options, which kept that environment working, now do nothing.

If TRELLIS.2 times out during mesh post-processing, raise **Mesh Generation Timeout** in **Advanced Preferences**.

## ComfyUI crashes or hangs while loading a model

Symptoms include ComfyUI exiting with `Windows fatal exception: access violation` during a model load, `The paging file is too small for this operation to complete`, `aimdo` read errors with Windows error 1450, or a sampler that stops at the first step while the GPU shows full load at low power.

These point to the system running out of memory, not to a broken model. Qwen Image 2.1 with its text encoder, TRELLIS.2 and Blender together need a lot of RAM and page file.

- Restart Windows if it has been running for a long time, and close memory-heavy programs (WSL and Docker reserve several GB).
- Give Windows a larger page file: a fixed 32–64 GB on a fast drive.
- Start ComfyUI with `--reserve-vram 2` (or more) when Blender and other GPU programs are open, so models are offloaded instead of overflowing into shared memory.
- If crashes continue, try `--disable-dynamic-vram` and `--disable-pinned-memory`.

For the ComfyUI that StableGen runs, add these options under **Port and arguments** (**Extra arguments**) in the add-on preferences; they apply the next time it starts.

## Out of GPU memory

- Lower **Target megapixels**, or keep **Fit camera resolution** enabled, in **Output & materials**.
- Use fewer cameras.
- For Qwen Image Edit, use a smaller GGUF model or the Nunchaku presets.
- For TRELLIS.2, choose a lower **Mesh generation resolution** or a lower **Sparse voxel budget**.
- Close other applications that use the GPU.

## The texture is not visible

The projection material is evaluated by Cycles. Switch the viewport to **Rendered** shading. In Solid or Material Preview shading, the texture appears only after you bake it.

Blender 5.0 is not supported. Use Blender 4.2 to 4.5 or Blender 5.1 and later.

## All meshes are textured

**Target objects** defaults to **All Visible**. Set it to **Selected** and select the meshes to texture, or hide the others.

## Poor results

- Start from a built-in preset for your architecture. See [Architectures and presets](Architectures-and-presets).
- Check camera coverage. Every surface you care about should face at least one camera directly. Try another placement mode or more cameras; see [Cameras](Cameras).
- Add view prompts such as `rear view` to stop the model from drawing a front on every side.
- In **Generate Sequentially**, the first camera sets the look. Change the [generation order](Cameras#generation-order) so a characteristic view comes first.
- Adjust ControlNet strength for SDXL. Too low ignores the geometry; too high can flatten the result.
- To fix individual views, select their cameras and use **Regenerate selected views**, or use [Local Edit or Masked Edit](Generation-modes).

## A generation appears stuck

Click the stop button in the footer and wait for the current ComfyUI request to finish. If StableGen still reports that it is busy, use **Reset stalled generation** in the **Recovery** group of the **Diagnostics** page (in the **More** menu). The page is shown while **Enable Debug Settings** is on in the preferences, as it is by default.
