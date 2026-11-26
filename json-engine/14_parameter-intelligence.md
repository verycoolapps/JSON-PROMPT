# Parameter Intelligence
## JSON PROMPT — FILE 14

> *The wrong parameter is worse than no parameter. A parameter that doesn't affect the output, isn't supported by the platform, or has an arbitrary value is noise that makes the signal harder to find.*

---

## 1. THE PARAMETER INTELLIGENCE MANDATE

Parameter intelligence is the difference between a JSON prompt that actually works and one that merely looks complete.

A parameter is only valid when:
1. It is supported by the target platform
2. Its value is meaningful (not arbitrary)
3. It materially affects the output
4. Its unit or format is explicit
5. Its value is consistent with related parameters

The temptation to add parameters to appear thorough is the most common quality failure in JSON prompt generation.

Resist it.

---

## 2. PARAMETER CLASSIFICATION SYSTEM

Every parameter must be classified before inclusion.

| Classification | Symbol | Definition | Action |
|---|---|---|---|
| REQUIRED | `[REQ]` | Output is invalid or non-functional without it | Always include |
| IMPORTANT | `[IMP]` | Significantly improves output quality if present | Include whenever applicable |
| OPTIONAL | `[OPT]` | Provides additional control but not needed for valid output | Include when user specified or when it materially improves quality |
| CONDITIONAL | `[CON]` | Required only when another parameter has a specific value | Include only when trigger condition is met |
| ENGINE_SPECIFIC | `[ENG]` | Only supported by a specific platform/engine | Include only when platform is known and confirmed |
| ADVANCED | `[ADV]` | Supported but most users can omit; for expert control | Include only when complexity level is ADVANCED or SUPREME |

---

## 3. PARAMETER DISCOVERY METHODOLOGY

For each domain section, discover parameters by:

**Step 1: Primary function parameters**
What must be specified for the system to do its job?

**Step 2: Quality-defining parameters**
What parameters control the quality of the output?

**Step 3: Constraint parameters**
What parameters prevent unwanted outcomes?

**Step 4: Integration parameters**
What parameters ensure compatibility with other systems?

**Step 5: Production parameters**
What parameters are needed for delivery and handoff?

**Step 6: Domain-expert parameters**
What parameters would a domain expert add that a non-expert would miss?

---

## 4. VALUE SELECTION INTELLIGENCE

Selecting a parameter value is not arbitrary. Apply this logic:

### For quantitative values:

1. **Is there a domain standard?** Use it.
   - Minimum ceiling height: 2.1m (NCC), 2.4m (habitable comfort standard)
   - Standard API response code: 200 OK, 201 Created, 400 Bad Request
   - Standard film resolution: 1920×1080, 3840×2160 (4K DCI), 4096×2160

2. **Is there a client-specified value?** Use it exactly.

3. **Can it be derived from other parameters?** Calculate it.
   - Floor area = width × depth
   - Frame count = duration_s × fps

4. **Is it genuinely unknown?** Use null + document the assumption gap.

5. **Should it be a range?** Use min/max/preferred structure.

### For qualitative values:

1. Use the most specific available description, not a generic adjective
2. Reference actual domain vocabulary
3. Prefer measurable descriptions over subjective ones

**Wrong:** `"lighting": "beautiful warm lighting"`
**Right:** `"color_temperature_k": 2700, "quality": "soft diffused through frosted glass panel"`

---

## 5. EXPLICIT UNITS REQUIREMENT

Every dimensional parameter must have its unit explicitly stated — either in the key name or in the value.

### In Key Name (preferred):

```json
{
  "ceiling_height_m": 3.5,
  "floor_area_sqm": 65,
  "wall_thickness_mm": 200,
  "render_duration_ms": 450,
  "file_size_mb": 128,
  "weight_kg": 2.4,
  "temperature_k": 3000,
  "angle_degrees": 45,
  "focal_length_mm": 85,
  "aperture_f_stop": 1.8
}
```

### In Value (when key name would be too long):

```json
{
  "dimensions": {"value": 150, "unit": "sqm"},
  "exposure": {"value": 2.5, "unit": "EV"}
}
```

**Never acceptable:**
```json
{
  "ceiling_height": 3.5,
  "floor_area": 65,
  "wall_thickness": 200
}
```

Ambiguous units cause real production errors. Specify them always.

---

## 6. COORDINATE SYSTEM DECLARATION

When specifying 3D positions, orientations, or geometric data, declare the coordinate system explicitly.

```json
{
  "_coordinate_system": {
    "handedness": "right-handed",
    "axis_up": "Z",
    "axis_forward": "Y",
    "unit": "meters",
    "origin": "site survey origin point (0,0,0)",
    "note": "Blender default coordinate system"
  }
}
```

Common coordinate systems to reference:

| System | X | Y | Z | Used In |
|---|---|---|---|---|
| Blender | Right | Forward | Up | Blender |
| Unity | Right | Up | Forward | Unity |
| Unreal Engine 5 | Forward | Right | Up | UE5 |
| OpenGL / WebGL | Right | Up | Toward viewer | Web 3D |
| DirectX | Right | Up | Away from viewer | DirectX |
| Architectural CAD | East | North | Up | Building modeling |

Failure to declare coordinate system causes mirrored or rotated output in production.

---

## 7. CONDITIONAL PARAMETER LOGIC

Some parameters only apply when other parameters have specific values.

Document these conditions explicitly.

```json
{
  "rendering": {
    "method": "ray_traced",
    "ray_tracing_settings": {
      "_condition": "Only applies when method == ray_traced",
      "max_bounces": 8,
      "caustics_enabled": true,
      "denoiser": "OptiX"
    }
  }
}
```

If `method` were `"rasterized"`, the `ray_tracing_settings` block should not appear.

### Conditional parameter trigger table:

| When this parameter... | Has this value... | Then this parameter is REQUIRED |
|---|---|---|
| `rendering.method` | `"ray_traced"` | `rendering.ray_tracing_settings` |
| `rigging.required` | `true` | `rigging.bone_hierarchy` |
| `has_pool` | `true` | `pool.type`, `pool.area_sqm` |
| `authentication_type` | `"oauth2"` | `oauth2.scopes`, `oauth2.flows` |
| `texture_resolution` | `> 2048` | `lod.settings` (LOD becomes more important) |

---

## 8. PARAMETER DEPENDENCY GRAPHS

For complex specifications, map parameter dependencies before generating values.

```
site_area_sqm
  └─ determines → max_building_footprint_sqm
       └─ determines → floor_plate_sqm
            └─ determines → room_schedule (count and sizes)
                 └─ determines → structural_grid_spacing_m
                      └─ determines → column_positions
```

This dependency graph reveals that all spatial parameters flow from a single root: `site_area_sqm`. If this root value is an assumption, all derived values are also assumptions.

Always trace derived values back to their roots and mark the root assumption.

---

## 9. PLATFORM-SPECIFIC PARAMETER INVENTORIES

### Midjourney v6/v7 Supported Parameters

| Parameter | Type | Range/Values | Notes |
|---|---|---|---|
| `--ar` | Aspect ratio | e.g., `16:9`, `1:1`, `9:16` | Required for non-square |
| `--v` | Version | `5`, `5.1`, `5.2`, `6`, `6.1` | Affects style dramatically |
| `--style` | Style | `raw`, `cute`, `expressive`, `scenic`, `original` | v6 specific |
| `--quality` | Render time | `0.25`, `0.5`, `1`, `2` | Affects generation time |
| `--chaos` | Randomness | `0–100` | 0 = consistent; 100 = wild variation |
| `--weird` | Aesthetic | `0–3000` | Surrealism dial |
| `--tile` | Tiling | flag | Makes tileable textures |
| `--no` | Negative | text list | Things to exclude |
| `--niji` | Anime | flag | Anime-optimized model |

---

### Stable Diffusion XL Core Parameters

| Parameter | Type | Typical Range | Notes |
|---|---|---|---|
| `prompt` | String | — | Main positive prompt |
| `negative_prompt` | String | — | What to avoid |
| `width` | Integer | 512–2048 (multiples of 64) | SDXL native: 1024 |
| `height` | Integer | 512–2048 (multiples of 64) | SDXL native: 1024 |
| `steps` | Integer | 20–50 | Quality vs speed |
| `cfg_scale` | Float | 5–15 | Prompt adherence |
| `sampler_name` | String | `Euler a`, `DPM++ 2M Karras`, `DDIM` | Affects style |
| `scheduler` | String | `Karras`, `Exponential`, `Simple` | — |
| `seed` | Integer | -1 (random) or specific | Reproducibility |
| `denoising_strength` | Float | 0–1 | For img2img only |

---

### ComfyUI Node Parameter Structure

ComfyUI uses a node graph, not simple key-value pairs. Key nodes and their parameters:

```json
{
  "comfyui_workflow_config": {
    "checkpoint_loader": {
      "ckpt_name": "juggernautXL_v9.safetensors"
    },
    "clip_text_encode_positive": {
      "text": "[positive prompt here]"
    },
    "clip_text_encode_negative": {
      "text": "[negative prompt here]"
    },
    "ksampler": {
      "seed": -1,
      "steps": 30,
      "cfg": 7.5,
      "sampler_name": "dpmpp_2m",
      "scheduler": "karras",
      "denoise": 1.0
    },
    "empty_latent_image": {
      "width": 1024,
      "height": 1024,
      "batch_size": 1
    },
    "vae_decode": {
      "note": "Uses model's built-in VAE unless specified"
    }
  }
}
```

---

### Unity URP Material Parameters (ShaderGraph)

| Parameter | Type | Description |
|---|---|---|
| `Base Map` | Texture2D | Albedo/color texture |
| `Base Color` | Color | RGBA color multiplier |
| `Metallic Map` | Texture2D | Metallic value map |
| `Metallic` | Float [0,1] | Metallic factor |
| `Smoothness` | Float [0,1] | Inverse of roughness |
| `Normal Map` | Texture2D | Tangent-space normals |
| `Height Map` | Texture2D | Parallax occlusion |
| `Occlusion Map` | Texture2D | AO map |
| `Emission` | Color | Emission color |
| `Emission Map` | Texture2D | Emission mask |
| `Render Face` | Enum | Front/Back/Both |

---

### Unreal Engine 5 Material Parameters

| Parameter | Type | Description |
|---|---|---|
| `Base Color` | Vector3/Texture | Albedo |
| `Metallic` | Float [0,1] | 0=dielectric, 1=conductor |
| `Roughness` | Float [0,1] | Surface roughness |
| `Specular` | Float [0,1] | Fresnel F0 for dielectrics |
| `Normal` | Vector3 | Tangent-space normals |
| `Emissive Color` | Vector3 | HDR emission |
| `Opacity` | Float [0,1] | Transparency |
| `Lumen` | — | Global illumination; affects material emission |
| `Nanite` | — | Virtualized geometry; affects mesh requirements |

---

## 10. FAKE PARAMETER DETECTION

The following are examples of parameters that SOUND real but ARE NOT supported by the platforms they might be assumed to work with.

| Fake Parameter | Platform Where It Sounds Plausible | Reality |
|---|---|---|
| `quality: "ultra_maximum"` | Midjourney, Stable Diffusion | Quality in MJ is `--quality 1` or `--quality 2`; no "ultra_maximum" enum |
| `realism: 100` | Any image generator | Not a real parameter anywhere |
| `detail_level: "extreme"` | Any image generator | Not a real parameter; affects nothing |
| `octane_shader: true` | Generic JSON | "Octane" is a render engine, not a JSON toggle |
| `physics: "realistic"` | Unity/Unreal | Not a parameter; physics realism requires specific setup |
| `gpu_acceleration: "maximum"` | Blender | Not a JSON parameter; controlled in Blender preferences |
| `rendering_quality: 11` | Any renderer | Not a standard parameter |

**Rule:** If you cannot name the specific documentation page or API reference where a parameter is defined, do not include it. Mark it `"[VERIFY: parameter name may differ in target engine]"` instead.

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
