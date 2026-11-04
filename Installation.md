StableGen has two parts: the Blender add-on and a ComfyUI server that runs the models. The add-on can install and run a ComfyUI of its own, use a ComfyUI you already have on the same computer, or connect to one on another machine.

Installation takes four steps:

1. [Install the add-on in Blender](#1-install-the-add-on).
2. [Set up ComfyUI](#2-set-up-comfyui) on the **ComfyUI setup** page of the StableGen panel.
3. [Install the models](#3-install-models) you need, on the same page.
4. [Set the output directory](#4-set-the-output-directory) in the add-on preferences.

For a ComfyUI on a server or a cloud GPU, install the models on that machine with the [command-line installer](#command-line-installer). To place every file by hand instead, follow [Manual installation](Manual-installation).

A video walkthrough of an earlier version is available from Polynox: [StableGen installation and basic usage](https://www.youtube.com/watch?v=EVNYAMnn_oQ). It was recorded before the ComfyUI setup page existed, and some labels have changed since.

## Requirements

| Component | Requirement |
|---|---|
| Blender | 4.2 to 4.5, or 5.1 and later. Blender 5.0 is not supported. |
| Operating system | Windows (x64), Linux (x64) or macOS on Apple Silicon. These are the platforms the add-on package declares. StableGen's own ComfyUI has been tested on Windows so far. |
| GPU | An NVIDIA GPU with CUDA is recommended for ComfyUI. SkinTokens auto-rigging, LATO.2 and the Nunchaku models need one, and the setup page does not offer them on macOS. See the [ComfyUI documentation](https://github.com/comfyanonymous/ComfyUI) for other hardware. |
| VRAM | About 8 GB for SDXL. Plan for 16 GB or more for Qwen Image Edit and Qwen Image 2.1. |
| ComfyUI | StableGen's own, installed from the StableGen panel, or a ComfyUI you installed yourself. TRELLIS.2 needs ComfyUI 0.42 or newer. |
| Disk space | About 5 GB for StableGen's own ComfyUI, the models (roughly 10 GB to over 50 GB depending on what you install) and generated output. |

On Blender 4.2 to 4.5, projection uses Open Shading Language and StableGen switches Cycles to CPU rendering while it builds projection materials. Blender 5.1 and later use native Raycast shader nodes and do not need OSL.

## 1. Install the add-on

1. Download the add-on ZIP for your system from the [Releases page](https://github.com/sakalond/stablegen/releases): `windows-x64`, `linux-x64` or `macos-arm64` (Apple Silicon). Do not extract it. Blender refuses a ZIP built for another platform.
2. In Blender, open **Edit > Preferences > Get Extensions** (or **Add-ons**).
3. Open the drop-down menu in the top-right corner and choose **Install from Disk**.
4. Select the ZIP file. StableGen is enabled after installation; if it is not, enable it in the **Add-ons** list.

You can also drag the ZIP file into the Blender window.

The add-on bundles its Python dependencies as wheels, so nothing else needs to be installed into Blender.

### Allow online access

StableGen communicates with ComfyUI over HTTP and WebSocket, so Blender's online access must be enabled even when ComfyUI runs on the same computer. Open **Edit > Preferences > System > Network** and enable **Allow Online Access**. Without it, the setup page cannot download ComfyUI or models, and the generate button reads **Enable online access in preferences**.

## 2. Set up ComfyUI

Press **N** in the 3D Viewport and open the **StableGen** tab. The first time, when no ComfyUI answers at the default address, the panel opens its **ComfyUI setup** page by itself. Later, open it from the **•••** (More) menu > **ComfyUI setup**.

![The ComfyUI setup page on first run: the three ways to get ComfyUI, Install StableGen's own (Recommended, about 5 GB), Use my ComfyUI folder and Connect to a server](images/installation/setup-choices.png)

Choose where ComfyUI comes from:

| Option | What StableGen does |
|---|---|
| Install StableGen's own (Recommended) | Installs a ComfyUI of its own into the **Install folder** you choose, with its own Python 3.12, PyTorch built for your GPU and a ComfyUI release StableGen was tested with: about 5 GB before models. Nothing is installed into your system Python. Choose the folder and click **Install ComfyUI**; the page lists the steps with their progress, and you can keep working meanwhile. Tested on Windows so far. |
| Use my ComfyUI folder | Uses a ComfyUI you already have on this computer: a portable, Git or Desktop install, or one that runs on your system Python. Choose the folder that contains `models` and `custom_nodes` (for the Windows portable build, the folder around it works too) and click **Use this folder**. StableGen installs models into it, and starts and stops it. |
| Connect to a server | Connects to a ComfyUI that runs elsewhere, at **Server address**, as earlier versions did. Click **Connect**. Install the models on that machine with the [command-line installer](#command-line-installer); see also [Using a remote ComfyUI server](#using-a-remote-comfyui-server). |

**Connect to a server** is the default, so an existing setup keeps connecting to the server address you set until you choose another option. Once a choice is made, the page shows it with a **Change** button. For StableGen's own ComfyUI, **Repair** checks every part and downloads what is missing or broken, and **Update** appears when a newer StableGen uses a newer ComfyUI.

### ComfyUI that StableGen runs

With StableGen's own ComfyUI or your ComfyUI folder, StableGen runs ComfyUI itself, hidden in the background:

- It starts ComfyUI when the StableGen panel or a generation needs it (**Start when needed, stop with Blender**, on by default) and stops it when Blender quits, unless **Keep running after Blender closes** is on. The next Blender session then uses the ComfyUI that is still running.
- If a ComfyUI is already running for that folder, StableGen connects to it instead of starting another. StableGen never stops or restarts a ComfyUI it did not start; **Stop** only disconnects from it.
- The status line on the setup page reads **Starting…**, **Running** (with the address and the GPU), **Stopped**, **Stopped unexpectedly** or **Not answering**, with **Start** or **Stop** beside it. After a crash, **Show log** opens ComfyUI's log and **Restart** starts it again; StableGen does not restart a crashed ComfyUI by itself.
- The panel footer shows the same: **Starting ComfyUI…** with the seconds it has taken, **Start** while ComfyUI is stopped, and **Log** and **Restart** after it stopped unexpectedly.
- ComfyUI starts on port 8188, or on the next free port when another program uses it. **Port and arguments** in the add-on preferences sets the port and extra command-line arguments, such as `--lowvram`.

With **Use Legacy Panel** enabled, the same choices are in the **ComfyUI** section of the add-on preferences, with the models listed below them, and the sidebar shows a **ComfyUI isn't set up yet** card that opens them.

## 3. Install models

Below the ComfyUI choice, the **Models** card lists what StableGen can install into the ComfyUI it runs, grouped by purpose: **Texturing** (SDXL, Qwen Image 2.1, Qwen Image Edit), **3D, maps and rigging** (TRELLIS.2, PBR maps, SkinTokens auto-rigging and LATO.2) and, while experimental architectures are enabled, **Experimental**. Less common entries, such as the extra SDXL and Qwen LoRAs, the Nunchaku model, Marigold V2 and the experimental architectures, are under **More**. Each row shows what it is for, its license and its download size, or **Installed**.

![The ComfyUI setup page while models install: StableGen's own ComfyUI, stopped, with Start and its two options, and the Models card with SDXL installed, Qwen Image 2.1 downloading with its progress, speed and time left, Qwen Image Edit and the PBR maps partly installed with Finish, and TRELLIS.2 and SkinTokens queued](images/installation/setup-models.png)

- **Install** downloads a model and the nodes it needs. While one install runs, the others wait in a queue (**Queued · next**, **2nd in line**). The **×** button cancels an install, or takes it out of the queue.
- A running install shows how much is downloaded, the speed and the time left. An interrupted download resumes where it stopped, and each finished file is checked before it is used. A row that is only partly installed offers **Finish**.
- Qwen Image 2.1, Qwen Image 2.1 Turbo and FIBO 2.0 Edit show their [license notice](#license-notices) first and install only after you click **Accept and install**.
- In your own ComfyUI folder, an install that would change ComfyUI's Python packages or move a custom node to another commit lists those changes first. StableGen saves your package versions before it installs, so you can roll back.
- The trash button removes a model: its model files and any unfinished downloads. In StableGen's own ComfyUI it also removes the model's nodes; in your folder it removes only StableGen's own nodes, since other workflows may use the rest. Files that another installed model still uses stay.
- A row marked **Needs a newer ComfyUI** uses nodes that your ComfyUI does not have yet; TRELLIS.2, for example, needs ComfyUI 0.42 or newer.
- After an install adds custom nodes, StableGen restarts the ComfyUI it started so that the nodes load. A ComfyUI that StableGen did not start must be restarted by you; the page says so.
- The refresh button beside the free disk space reads the installed models again.

### The Install line under Architecture

When the models of the selected architecture are missing, a line under **Architecture** says so on every page of the panel and offers a fix:

![The line under Architecture in four states: Qwen Image 2.1 isn't installed with Install · 14.3 GB; Installing Qwen Image 2.1 with the downloaded size and a progress bar; Qwen Image 2.1 isn't on your ComfyUI with Set up; Qwen Image 2.1 isn't on the server with Copy command](images/installation/install-line.png)

| Line | Button |
|---|---|
| *Model* isn't installed | **Install** downloads it into the ComfyUI StableGen runs. The line then shows the download's progress, and its **×** cancels it. For a model with a [license notice](#license-notices), **Install** opens the setup page to show the notice first. |
| *Model* isn't on your ComfyUI | Shown for a server address on this computer. **Set up** switches to **Use my ComfyUI folder** with that ComfyUI's folder, so StableGen can install into it. |
| *Model* isn't on the server | **Copy command** copies the `installer.py` command that installs the model; run it on the server. |

## 4. Set the output directory

Open **Edit > Preferences > Add-ons > StableGen**. In the StableGen panel, the gear icon in the panel header opens the same page.

![The StableGen add-on preferences: (1) the ComfyUI section with Use, the install folder, the status with Log and Stop, the two start and stop options, Port and arguments and the button that opens the models in the StableGen panel, and (2) Output Directory, then the interface and feature options](images/installation/prefs.png)

| Preference | Purpose |
|---|---|
| ComfyUI (1) | The same choices as the setup page: **Use** (**StableGen's own**, **My ComfyUI folder** or **Remote server**), the folder or **Server Address**, the status with **Log** and **Start** or **Stop**, the start and stop options, and **Port and arguments**. With the StableGen panel, **Install models in the StableGen panel** opens the setup page. |
| Output Directory (2) | Folder where StableGen saves generated images, bakes and exports. Generation is disabled until this is set to an existing folder. See [Output files](Output-files). |
| Server Address | Host and port of the ComfyUI server, shown for **Remote server**. Default `127.0.0.1:8188`. The refresh button next to it checks the connection and reloads the model lists. When StableGen runs ComfyUI itself, it sets the address of the ComfyUI it started. |
| Use Legacy Panel | Show the original sidebar panel instead of the current one. **Reset Tips** shows dismissed hints again. |
| Save Blend File | Save a copy of the `.blend` file with packed textures in the output folder after each generation. |
| Enable 3D Printing | Show the 3D printing palette and exporters. See [Export](Export#3d-printing). |
| Enable Experimental Texturing Features | Show research controls and let their saved values take effect. |
| Enable Experimental Architectures | Show MOSS Image, Qwen Image 2.1 Turbo and FIBO 2.0 Edit and their presets. On by default. See [Architectures and presets](Architectures-and-presets#experimental-architectures). |
| Enable Deprecated Architectures | Show FLUX.1 and FLUX.2 Klein and their presets. |
| Enable Scene Queue | Show the Scene Queue. See [Batch processing](Batch-processing-and-the-Scene-Queue#scene-queue). |
| ControlNet Model Assignments | Which guidance types (Depth, Canny, Normal) each ControlNet model on the server supports. Refresh the list after adding models. StableGen guesses the types from the file names; correct any that are wrong. |

**Advanced Preferences** contains the viewport camera overlay color, **Enable Debug Settings** (the **Diagnostics** page, on by default) and network timeouts. Raise **Mesh Generation Timeout** if TRELLIS.2 post-processing on a slow server times out.

## Using a remote ComfyUI server

On the setup page, choose **Connect to a server**, enter the remote machine's address and port in **Server address**, for example `192.168.1.20:8188`, and click **Connect**. ComfyUI only accepts connections from the local machine by default, so start it with `--listen` (for example `python main.py --listen 0.0.0.0`) and allow the port through the firewall.

StableGen uploads its renders to the server and downloads the results through the ComfyUI API, so the two machines do not need a shared file system. Large transfers are subject to **Transfer Timeout** in the advanced preferences.

Install the models on the server with the command-line installer below. When a model is missing there, **Copy command** on the line under **Architecture** copies the matching command.

## Command-line installer

For a ComfyUI on a server or a cloud GPU, or to install without Blender, run the installer on the machine that runs ComfyUI. It installs the same packages as the setup page. `installer.py` in the root of this repository runs `stablegen/setup/installer.py`, which also works on its own if you copy only that file to the server. It needs Python 3.8 or later and Git on the `PATH`; no extra Python packages are needed, and with `tqdm` installed, downloads show progress bars.

```bash
python installer.py <ComfyUI>
```

If you omit the path, the script asks for it. It checks that the folder contains `models` and `custom_nodes` (for the Windows portable build, either the outer folder or the `ComfyUI` folder inside it works), finds the Python ComfyUI runs with, then shows a menu of packages. Choose one package or several, for example `3,8`. The installer lists every component, the download size and the free disk space, and asks for confirmation. At the end it prints a summary of what was installed, what was already there and what failed. Files that are already complete are skipped, and an interrupted download resumes where it stopped, so you can run it again at any time. Restart ComfyUI afterwards so it loads the new custom nodes.

`python installer.py --create-comfyui <folder>` sets up StableGen's own ComfyUI in `<folder>/ComfyUI`, as the setup page does, or repairs and updates the one there. Then install packages into it with `python installer.py <folder>/ComfyUI --packages ...`.

### Packages

| # | Package | Enables | Approx. download |
|---|---|---|---|
| 1 | Minimal Core | IPAdapter and SDXL Lightning LoRA. You supply an SDXL checkpoint and ControlNet models. | 7.3 GB |
| 2 | Core + Preset Essentials | Package 1 plus the depth ControlNet the built-in SDXL presets use. You supply an SDXL checkpoint. | 9.8 GB |
| 3 | Full SDXL Setup (recommended) | Package 2 plus optional ControlNet and LoRA models and the PBR nodes (Marigold, StableDelight). You supply an SDXL checkpoint. | 19.3 GB |
| 4 | Complete SDXL | Package 3 plus the RealVisXL V5.0 checkpoint. | 26.3 GB |
| 5 | Qwen Core | Qwen Image Edit 2509 (GGUF), its VAE and text encoder, a Lightning LoRA and the GGUF loader node. | 20.3 GB |
| 6 | Qwen Extras | Package 5 plus additional Qwen Lightning LoRAs. | 22.6 GB |
| 7 | Qwen Nunchaku | Package 5 plus the Nunchaku nodes, the Nunchaku engine built for your Python, PyTorch and platform, and the Int4 Nunchaku model. | 33.0 GB |
| 8 | TRELLIS.2 | [Mesh generation](TRELLIS.2-mesh-generation) on ComfyUI's native TRELLIS.2 nodes (ComfyUI 0.42 or newer): Comfy-Org's TRELLIS.2 4B model, its shape and texture VAEs, the DINOv3 image encoder, BiRefNet background removal, and StableGen's small voxel budget node. | 13.1 GB |
| 9 | Marigold IID | The Marigold node for PBR extraction. Its models download on first use. | 0.01 GB |
| 10 | StableDelight | The StableDelight node and model, plus the Marigold node. | 3.3 GB |
| 12 | Marigold V2 | Optional Marigold V2 albedo and normal models: the int8 Qwen Image Edit 2509 base plus LoRAs, VAEs and conditionings. Uses ComfyUI core nodes (September 2026 or newer). See [PBR maps](PBR-maps). | 23.3 GB |
| 13 | Qwen Image 2.1 | The Qwen Image 2.1 int8 model, its Qwen3-VL 8B text encoder (`qwen3vl_8b_w4a8.safetensors`) and VAE (`qwen_image_2.1_vae_bf16.safetensors`), the file names StableGen expects. Uses ComfyUI core nodes (September 2026 or newer). | 14.3 GB |
| 14 | SkinTokens | The StableGen SkinTokens node for [auto-rigging](Rigging-and-animation). Its setup builds SkinTokens in a separate Python environment with its own PyTorch and downloads the checkpoints, leaving ComfyUI's Python untouched. Needs an NVIDIA GPU. | 9.0 GB |
| 15 | Qwen Image 2.1 Turbo (experimental) | The Qwen Image 2.1 Turbo int8 model, plus the Qwen Image 2.1 text encoder and VAE unless package 13 installed them. | 13.9 GB |
| 16 | MOSS Image (experimental) | The MOSS-Image int8 model, its Qwen3.5 9B text encoder, VAE and color/depth control adapter. Needs ComfyUI 0.42.3 or newer. | 15.0 GB |
| 17 | FIBO 2.0 Edit (experimental) | The Bria FIBO 2.0 Edit Turbo int8 model, its Qwen3-VL 4B text encoder and the FLUX.2 VAE. Needs a ComfyUI build with native FIBO 2.0 support (master branch, October 2026). | 13.0 GB |
| 18 | LATO.2 low-poly remesh | The [ComfyUI-LATO2](https://github.com/sakalond/ComfyUI-LATO2) node for [low-poly remeshing](TRELLIS.2-mesh-generation#lato2-low-poly-remesh). Its setup builds LATO.2 in its own Python environment (PyTorch 2.8 for CUDA 12.8) and downloads its weights and DINOv2; ComfyUI's Python only gets `uv`. Needs an NVIDIA GPU. | 12.2 GB |

The [experimental architectures](Architectures-and-presets#experimental-architectures) and TRELLIS.2 use ComfyUI core nodes, so apart from TRELLIS.2's voxel budget node no custom nodes are installed for them. Package 11 installs the deprecated FLUX.2 Klein and is kept only for existing setups.

Sizes include first-use downloads where noted. The first run that needs those models takes longer.

Common combinations:

| Goal | Packages |
|---|---|
| Texturing with SDXL | 3, or 4 to include a checkpoint |
| Texturing with Qwen Image Edit | 5, 6 or 7 |
| Texturing with Qwen Image 2.1 | 13 |
| Mesh generation and Qwen Image 2.1 texturing (the Qwen TRELLIS.2 presets) | 8 and 13 |
| Mesh generation and SDXL texturing | 3 (or 4) and 8 |
| Prompt to a rigged character | 8, 13 and 14 |
| Low-poly remeshing | 18 |
| Add PBR extraction to a Qwen setup | 10 (packages 3 and 4 already include it) |
| Try the experimental architectures | 15, 16 and 17 |

Custom nodes are installed at the commits StableGen was tested with. Nodes you already have are left at their current version with a note in the summary; add `--update-nodes` to move them to the tested commits.

### License notices

The installer, like the setup page, shows a license notice and asks you to acknowledge it for these packages:
- **Qwen Image 2.1 (13) and Qwen Image 2.1 Turbo (15):** released under the [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), which allows non-commercial use only (research or evaluation). Qwen Image Edit 2509 is Apache 2.0.
- **FIBO 2.0 Edit (17):** released under [CC BY-NC 4.0](https://huggingface.co/briaai/Fibo-2.0-edit-turbo), non-commercial use only; commercial use needs an agreement with Bria.

MOSS Image (16) is Apache 2.0. TRELLIS.2 and BiRefNet (8) are MIT, and TRELLIS.2's image encoder, Meta's DINOv3, has its own license; see [TRELLIS.2 third-party licenses](TRELLIS.2-mesh-generation#third-party-licenses).

The [SkinTokens](https://github.com/VAST-AI-Research/SkinTokens) code and [model weights](https://huggingface.co/VAST-AI/SkinTokens) are MIT-licensed, as are [LATO.2](https://github.com/LoHhhha/LATO.2) and its weights.

### Command-line options

| Option | Effect |
|---|---|
| `--packages 3,8` | Install these packages without the menu. Package names such as `qwen_image_21` or `lato2`, as the setup page's **Copy command** uses them, work too. |
| `--yes` | Answer yes to every question, including the license notices, for unattended installs. |
| `--accept-notices qwen21,fibo` | Accept these license notices without asking. |
| `--list` | List the packages and what each one installs. |
| `--dry-run` | Show what would be installed and change nothing. |
| `--verify` | Check the installation: model files are in place and ComfyUI registers every node the packages need. The installer starts ComfyUI briefly in the background for this, or uses a running one with `--server 127.0.0.1:8188`. With `--packages` it runs after installing; with `--packages` and `--dry-run` it only checks; alone it checks every package that is completely installed. |
| `--verify-hashes` | Also check the SHA-256 of Hugging Face downloads, including files already present. Slow for large files. |
| `--update-nodes` | Move custom nodes that are already installed to the tested commits. |
| `--python <path>` | The Python ComfyUI runs with, if the installer does not find it. It looks for the portable build's `python_embeded` and for `venv` or `.venv` folders. |
| `--git <path>` | The Git to use, if it is not on the `PATH`. |
| `--ignore-disk-space` | Install even when the estimate says the drive is too full. |
| `--create-comfyui <folder>` | Set up StableGen's own ComfyUI in this folder, or repair and update it. |
| `--status` | Report ComfyUI's Python, the GPU and the state of every package, and change nothing. |

For gated Hugging Face models, set the `HF_TOKEN` environment variable to your access token.

```bash
python installer.py <ComfyUI> --packages 13,14 --yes --verify
```

The installer exits with a non-zero code when a component fails, so scripts can tell. `--repair` and `--check`, which kept the old TRELLIS.2 node's environment in step with ComfyUI, are no longer needed and do nothing.
