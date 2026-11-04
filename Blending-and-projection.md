StableGen generates one image per camera and projects each image back onto the surfaces that camera sees. Where several cameras see the same surface, their colors are mixed. The **Blending** page of the StableGen panel controls that mix. (The legacy panel calls this section **Viewpoint Blending Settings**.)

![The Blending page: (1) Angle rejection, (2) View preference, (3) Prioritize earlier views, (4) Visibility & source quality and (5) Depth / part projection guard](images/blending/settings.png)

## How views are weighted

For every surface point and every camera, StableGen computes a weight:

1. The weight is 0 if the point is outside the camera's frame or hidden behind other geometry.
2. It is 0 if the surface faces away from the camera by more than the **Discard angle**.
3. Otherwise it is cos(angle)<sup>exponent</sup>, where *angle* is between the camera's view ray and the surface normal and *exponent* is the **View weight exponent**. A surface seen straight on gets the most weight.

Each point takes the weighted average of the cameras' colors. A point seen by only one camera takes that camera's color; a point seen by none shows the **Fallback Color** (in **Output & materials** on the **Texture** page).

Each view also fades out toward the edges of its image frame (**Image-frame fade**, on by default), so where another view continues the surface, the edge of a frame does not leave a hard seam. The setting and its width are shown in the [Local Edit](Generation-modes#local-edit) mode settings, but the fade applies to every projection.

To see how your own cameras blend, open the **Diagnostics** page from the **More** menu and choose **View colors** (**Solid Colors** in the legacy panel). It shows one solid color per camera, mixed by the same view weights as the texture. On textures that are already projected, it swaps each view's image for its color, which takes well under a second; otherwise it projects the colors first, without generating anything. The page is shown while **Enable Debug Settings** is on in the add-on preferences, as it is by default. The figures below use it on a sphere with four cameras.

Blending settings affect generation as well as the finished texture: in **Generate Sequentially** and the image-editing workflows, each new view receives a render of the texture blended so far as context. After generating, **Reproject** (in the footer) rebuilds the projection from the saved images with the current settings, without generating anything. Settings whose tooltip says "Reproject to apply" take effect only after reprojecting.

## Angle rejection

| Setting | Default | Effect |
|---|---|---|
| Discard angle | 90° | A camera contributes nothing to surfaces it sees at a steeper angle than this. Grazing views carry stretched, low-detail texture; lowering the angle to around 65° hides it when cameras surround the object. Too low leaves gaps that show the fallback color. |
| Resets, Reset angle (°) | off, 90° | Apply a different angle to the finished material after generation. Generation keeps the main angle; the generated images are not changed. |

![Four cameras around a sphere, each projecting one solid color, seen from between the red and the green camera with View weight exponent 3. At a discard angle of 90° the cameras cover everything they see; at 75° and 60° they drop the surfaces they see at a steep angle, and the gaps show the fallback color (light gray here)](images/blending/discard-angle.webp)

## View preference

| Setting | Default | Effect |
|---|---|---|
| View weight exponent | 3 | How strongly each point prefers its most direct camera. Low values blend overlapping views evenly, which smooths seams but can blur detail or show faint doubles where views disagree. High values let one camera dominate each area: sharper, with visible seams where cameras disagree. Very high values (the Voronoi presets use 1000) split the surface into hard camera regions. |
| Resets, Reset exponent | off, 15 | Apply a different exponent to the finished material after generation, for example a soft blend while generating and a sharper one afterwards. |

![The same sphere and cameras with View weight exponent 1, 3, 15 and 1000. At 1 the red and green views mix across most of the sphere, and the color jumps where the green camera's view ends. Higher exponents narrow the mix to a band, and at 1000 every point takes the color of its most direct camera](images/blending/exponent.webp)

With generated images, a wide mix averages views that disagree slightly, which shows as soft or doubled detail; a narrow one keeps each view's detail and makes the seam between views sharper.

## Prioritize earlier views

| Setting | Default | Effect |
|---|---|---|
| Prioritize earlier views | off | Bias the mix toward views generated earlier, so later views replace their colors less readily. Useful in sequential generation, where the first views set the appearance. |
| Priority Strength | 0.5 | How strongly earlier views resist replacement. |

The bias follows a smooth curve: a later view's share shrinks gradually instead of being cut off below a threshold, so transitions such as the image-frame fade stay soft. This changes only the color mix. It does not mark earlier views as more reliable; see **Confidence-gated context** [below](#related-settings-on-other-pages) for that.

## Visibility and source quality

| Setting | Default | Effect |
|---|---|---|
| Allow backface projection | on | Use two-sided projection weights, as in earlier versions. Disable it for characters and closed meshes so a camera cannot write through back-facing surfaces. |
| Weight by view quality | off | Prefer views that see the surface more directly and with more projected detail. This estimates geometric observation quality, not the artistic quality of the images. Part of the **Precise+** presets ("Acquisition Quality Weighting"). |
| Distance weight | 1 | Shown with **Weight by view quality**: how much nearer views win where views overlap. At 1, a view from half the distance weighs twice as much; 0 ignores distance. |
| Bake transform-stable visibility | off | Compute visibility once per vertex instead of with shader raycasts, so the projected texture survives moving, rotating or scaling the object. Weights are then per vertex rather than per pixel, so use it on meshes with enough vertices. |
| Object-relative projection | off | Keep per-pixel visibility, but test it in the frame the object had when the views were projected, so the texture survives moving the object or the cameras. Blender 5.1 and later. See [Object-relative projection](#object-relative-projection). |
| Texturing frame | 1 | For animated or rigged objects, the frame whose pose is used for visibility, projection and baking. |

## Object-relative projection

The projected images are always stored on the mesh, so they move with the object. Which camera colors each point, however, is worked out while the material is evaluated: the occlusion raycasts, the angle between the surface and each camera, whether the point is inside the camera's frame, and its distance. By default these tests use the cameras' positions in the scene. Moving, rotating or scaling an object after projection, moving a camera, or adding an object in front of a camera therefore changes their result, and the texture shows black patches where every camera now seems hidden or out of frame, and mixed-up views where another camera now wins.

**Object-relative projection** (**Object-Relative Projection** in the legacy panel), in **Visibility & source quality**, runs these tests in the frame the object had when the views were projected:

- The frame, angle and distance tests use the cameras as they were relative to the object.
- Self-occlusion is still ray traced for every pixel, against the object alone, from the camera carried along with the object.
- Occlusion by other objects comes from ownership maps: for each camera, a render taken at projection time of which object each pixel showed.

The texture then stays in place when the object moves, rotates or scales, when cameras are moved or removed, and when objects are added later.

![A textured character moved 0.6 m and turned 30 degrees after projection. With world-space projection, black streaks and blotches cover her face, jacket and jeans; with object-relative projection her texture is intact](images/blending/object-relative.webp)

It is off by default and needs Blender 5.1 or later. The object's frame and the ownership maps are recorded when the views are projected, so turn it on before generating, or reproject before you move anything. It has no effect together with **Bake transform-stable visibility**, which takes precedence (orthographic cameras always use baked visibility).

It follows the object as a whole. It does not make up for a mesh that deforms after projection, for example under an armature, and applying the object's transform (**Apply Transform**) after projection changes the mesh's own coordinates, so the recorded frame no longer matches.

## Depth / part projection guard

At depth boundaries, such as a hand in front of a dress, each generated image paints the foreground color right up to the silhouette. A small misalignment between the image and the mesh then spills that color onto the surface behind. The **Depth/Part Projection Guard** (DPPG) stops each camera from projecting in a band along depth and object or material boundaries, so cameras that see the hidden surface cleanly fill it instead. It is off by default and part of the **Precise+** presets.

![A red column and a blue sphere in front of a tiled wall, projected from three views whose images paint the objects about 10 pixels too wide. Left: one of those views. Middle: with the guard off, each view leaves red and blue outlines of the objects on the wall behind them. Right: with the guard on, the wall is clean](images/blending/dppg.webp)

In this synthetic scene, each of the three views paints the objects about 10 pixels wider than the geometry. The figure uses a **Background margin** of 20 px; widen the margin when generated views are misaligned by more than the default 3 px.

| Setting | Default | Effect |
|---|---|---|
| Background margin (px) | 3 | Width of the suppressed band on the farther (background) surface, in pixels of the generated image. 0 disables it. |
| Depth-aware margins | on | Use separate margins for the nearer and the farther surface where depth order is clear. Without it, protection is symmetric. |
| Foreground margin (px) | 0 | Width of the suppressed band on the nearer side. 0 keeps the visible foreground, such as a chin or a hand, intact. |
| Depth threshold | 0.05 | Smallest depth change treated as a boundary. Higher values ignore small steps. |
| Coverage rescue | 0.25 | When guarding would leave a surface only to much weaker views, relax the guard there instead of leaving it poorly covered. 0 disables rescue. |
| Guard feather width (px) | 12 | Width of the transition beside a guarded boundary. 0 gives a hard edge. |
| Guard render scale | 2× | Render the guard masks at a higher resolution to reduce jagged edges. Higher scales cost render time and memory. |
| Guard feather method | Original | How the feather interacts with the View weight exponent: **Original** multiplies the sharpened weights by the feather; **Local Unsharpen** uses unsharpened weights inside the feather band; **Boundary Crossfade** crossfades between camera combinations as the masks fade; **Surface Blend (Preview)** solves the camera contributions along the mesh (depends on mesh density, base projection only). |

All guard settings apply on **Reproject**.

## Related settings on other pages

| Setting | Where | Effect |
|---|---|---|
| Confidence-gated context | **Texture** page, **Image guidance**, **Sequential context** | Replaces the context weighting: each later view keeps only the context whose best earlier view reaches **Minimum trusted view quality** (default 0.5), and everything below it is blanked to the missing-context color and generated again. Part of the **Precise+** presets. It decides what later views must keep, not how colors are mixed. |
| Regularize context boundary, Context expansion (px), Fallback cleanup | **Texture** page, **Image guidance**, **Sequential context** | Clean up the context renders, with confidence gating on or off. **Regularize context boundary** (off by default) drops small kept islands and fills small holes in the missing-context mask; **Context expansion (px)** (default 1) grows the missing regions before the render is sent; **Fallback cleanup** recolors leftover fallback color in each later view before it is projected. |
| Hard view segmentation | **Texture** page, **Image guidance**, Qwen sequential context | With a high View weight exponent, each surface region belongs to the camera with the dominant projection weight during generation. Used by the Voronoi presets. |
| Smooth previous-view coverage, Apply view exponent to visibility mask | **Texture** page, **Mode settings** (Generate Sequentially) | Shape the mask of already-covered surface that each new view inpaints around. |
| Angle-based blending, Image-frame fade, Projection silhouette fade, Match viewport colors | **Texture** page, **Mode settings** (Local Edit) | How Local Edit views blend over the existing texture. **Image-frame fade** also fades every other projection at its frame edges. See [Generation modes](Generation-modes#local-edit). |
