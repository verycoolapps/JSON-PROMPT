# Visual and Image Generation Intelligence
## JSON PROMPT — FILE 19

> *A great image prompt does not describe what an image looks like — it describes how to CREATE the image, as a skilled director of photography would.*

---

## 1. IMAGE PROMPT ANATOMY

A complete image generation JSON prompt contains these layers, from most to least critical:

```
1. SUBJECT      — What is in the image?
2. COMPOSITION  — Where is it placed? How is it framed?
3. LIGHTING     — How is it illuminated?
4. CAMERA       — How is it captured?
5. ENVIRONMENT  — Where does it exist?
6. ATMOSPHERE   — What is the mood?
7. STYLE        — What does it look like aesthetically?
8. MATERIAL     — What are surfaces made of?
9. CONSTRAINTS  — What must NOT be in the image?
10. OUTPUT      — What format/size/engine settings?
```

Every layer must be considered. Skipping subject specification produces generic output. Skipping lighting specification leaves quality entirely to chance.

---

## 2. SUBJECT SPECIFICATION

### Primary Subject

The primary subject must be specific and hierarchically organized.

**Wrong:**
```json
{"subject": "a warrior"}
```

**Correct:**
```json
{
  "subject": {
    "primary": "female warrior, late 20s, Polynesian heritage, athletic build built through years of ocean navigation and combat",
    "distinctive_features": "coral-woven hair, traditional tattoos on forearms and shoulders (Polynesian koru patterns), ocean-worn leather armor",
    "expression": "calm strategic focus — she is assessing, not afraid",
    "posture": "weight distributed, spear held horizontally at hip — ready but not aggressive",
    "secondary": "ceremonial spear — dark wood shaft, obsidian tip, bound with braided palm fiber",
    "emotional_core": "strength derived from identity, not defiance"
  }
}
```

### Secondary Subjects

What else is in the image? Secondary subjects must support the primary without competing.

```json
{
  "secondary_elements": [
    {
      "element": "volcanic rock outcropping",
      "role": "compositional anchor — provides grounding below the warrior's feet"
    },
    {
      "element": "ocean horizon",
      "role": "environment context — establishes Pacific island setting at distance"
    }
  ],
  "background_complexity": "moderate detail — recognizable context without competing with subject"
}
```

---

## 3. COMPOSITION SPECIFICATION

Composition is the architecture of an image. Poor composition produces good subjects in bad images.

```json
{
  "composition": {
    "framing": {
      "type": "medium shot — from mid-thigh to 15cm above head",
      "note": "Leaves compositional breathing room above and below; avoids claustrophobic crop"
    },
    "rule_of_thirds": {
      "subject_placement": "face at upper-left intersection",
      "implied_negative_space": "right third reserved for ocean horizon — visual breathing room in direction of gaze"
    },
    "visual_weight": {
      "primary_weight": "subject — 60% visual mass",
      "secondary_weight": "volcanic rock — 25% visual mass",
      "tertiary_weight": "sky and ocean — 15% visual mass"
    },
    "leading_lines": "spear diagonal leads eye from bottom-left to subject's face at upper-left intersection",
    "depth": {
      "foreground": "volcanic rock texture, slightly out of focus",
      "midground": "warrior in sharp focus",
      "background": "ocean and sky, heavily defocused"
    },
    "aspect_ratio": "2:3 vertical portrait (667:1000)"
  }
}
```

---

## 4. LIGHTING SPECIFICATION

Lighting is the single greatest determinant of image quality. Specify it with the precision of a cinematographer.

```json
{
  "lighting": {
    "key_light": {
      "type": "natural directional — afternoon sun through overcast layer",
      "direction": "camera-left, elevated 30° above horizon",
      "quality": "partially diffused — soft but directional; not flat",
      "color_temperature_k": 5200,
      "intensity_relative": 1.0,
      "shadow_behavior": "soft edge shadows — penumbra width approximately 20% of shadow width"
    },
    "fill_light": {
      "type": "sky-reflected ambient",
      "direction": "above and around — omnidirectional sky dome",
      "color_temperature_k": 6500,
      "intensity_relative": 0.3,
      "ratio_to_key": "1:3",
      "purpose": "lift shadow detail without eliminating shadow depth"
    },
    "rim_light": {
      "type": "ocean reflection — practical motivated",
      "direction": "back-right, low angle (reflected from water surface)",
      "color_temperature_k": 4800,
      "intensity_relative": 0.4,
      "purpose": "edge-separate warrior from background sky; emphasize spear silhouette"
    },
    "practical_lights": "none — entirely natural illumination",
    "shadow_direction": "falls toward camera-right, slightly forward",
    "overall_quality": "dramatic but grounded — not theatrical studio; this is real outdoor light"
  }
}
```

---

## 5. CAMERA SPECIFICATION

```json
{
  "camera": {
    "type": "Full-frame DSLR or mirrorless equivalent",
    "lens": {
      "focal_length_mm": 85,
      "type": "prime lens — no zoom compression",
      "note": "85mm is the classic portrait focal length — compresses perspective slightly, flatters facial proportions"
    },
    "aperture": {
      "f_stop": 2.0,
      "depth_of_field_effect": "face sharp, background progressively defocused at approximately 2m from focal plane"
    },
    "perspective": {
      "camera_height": "slightly below eye level — 1.4m from ground",
      "purpose": "creates mild upward perspective, adds weight and authority to subject"
    },
    "exposure": {
      "note": "expose for skin tone in key light; allow background sky to run slightly bright"
    },
    "motion": "static — no camera movement in this frame"
  }
}
```

---

## 6. MATERIAL SPECIFICATION (PBR)

For photorealistic renders, specify PBR material properties.

```json
{
  "material_specifications": {
    "skin": {
      "base_color": "warm brown, Fitzpatrick scale 5",
      "subsurface_scattering": "enabled — 15% subsurface, warm red-orange SSS color",
      "roughness": 0.65,
      "note": "Healthy outdoor skin — not oily, not chalky; sun-exposed Polynesian heritage"
    },
    "leather_armor": {
      "base_color": "dark warm brown #3D2010",
      "roughness": 0.85,
      "metallic": 0.0,
      "normal_map_detail": "medium — battle-worn creases and compression marks",
      "surface_condition": "well-maintained but used; not fresh from the shop"
    },
    "obsidian_spearhead": {
      "base_color": "near-black with deep teal iridescence #0A0E0D",
      "roughness": 0.05,
      "metallic": 0.0,
      "note": "Obsidian is a volcanic glass — extremely high specular, near-mirror polish on worked faces"
    },
    "coral_woven_hair_ornaments": {
      "base_color": "bleached coral pink-white",
      "roughness": 0.9,
      "subsurface_scattering": "subtle — coral is porous, allows slight translucency"
    }
  }
}
```

---

## 7. ATMOSPHERE AND ENVIRONMENT

```json
{
  "environment": {
    "setting": "coastal volcanic island — South Pacific, Hawaii or Vanuatu equivalent",
    "time_of_day": "mid-afternoon, 3–4pm",
    "weather": "partly cloudy — dramatic sky with cumulus buildup; not stormy",
    "season": "dry season — vegetation green but not lush rainy-season green"
  },
  "atmosphere": {
    "air_quality": "clear marine air — slight ocean haze at the furthest distance",
    "humidity_visual": "subtle moisture shimmer not visible at this focal length",
    "volumetric_elements": "none needed — overcast layer eliminates direct sun shafts",
    "emotional_tone": "timeless — this could be any century; no modern intrusion"
  }
}
```

---

## 8. STYLE AND ART DIRECTION

```json
{
  "art_direction": {
    "primary_style": "editorial photography — National Geographic hero portrait aesthetic",
    "references": [
      "Jimmy Nelson — 'Before They Pass Away' portrait series (reverential, intimate, technically precise)",
      "Lynsey Addario — documentary portrait (grounded in reality, emotional depth)",
      "Annie Leibovitz — epic but intimate hero portraits"
    ],
    "explicitly_not": [
      "stock photo warrior (sword raised, dramatic explosion background, cliché pose)",
      "fantasy game art (exaggerated proportions, oversaturated, excessive armor detail)",
      "Instagram travel photography (bright, happy, oversaturated)",
      "white studio background"
    ],
    "post_processing": {
      "color_grade": "slightly desaturated overall; warm midtones, cool shadows, lifted blacks",
      "skin_tone_treatment": "natural — no skin smoothing or over-processing",
      "contrast": "medium-high — retain shadow detail while maintaining drama"
    }
  }
}
```

---

## 9. NEGATIVE PROMPT ENGINEERING

Negative prompts are as important as positive prompts. Specify what to exclude.

```json
{
  "negative_constraints": {
    "content_exclusions": [
      "modern elements (watches, synthetic fabric, plastic)",
      "stereotypical fantasy tropes (magical glowing, wings, unrealistic body proportions)",
      "historical anachronisms inconsistent with Pacific island context"
    ],
    "quality_exclusions": [
      "blurry, out of focus (except intentional DOF)",
      "overexposed highlight clipping",
      "muddy shadow detail loss",
      "JPEG compression artifacts",
      "chromatic aberration (unless period-accurate lens)"
    ],
    "style_exclusions": [
      "cartoon, anime, illustration style",
      "hyperrealistic uncanny valley skin",
      "stock photo smile",
      "overly symmetrical artificial composition"
    ],
    "sd_negative_prompt": "blurry, low quality, artifacts, cartoon, anime, modern clothing, fantasy, magical, wings, glowing, oversaturated, overexposed, plastic, synthetic, stereotypical"
  }
}
```

---

## 10. ENGINE-SPECIFIC CONFIGURATIONS

### Stable Diffusion XL

```json
{
  "sdxl_configuration": {
    "model_recommendation": "RealVisXL V5 or Juggernaut XL v9",
    "prompt": "polynesian female warrior, 85mm portrait lens, afternoon sun, editorial photography, National Geographic, natural lighting, volcanic rock, Pacific ocean background, traditional tattoos, leather armor, obsidian spear, desaturated color grade",
    "negative_prompt": "blurry, cartoon, anime, fantasy, modern, plastic, low quality, artifacts, overexposed, oversaturated",
    "steps": 35,
    "cfg_scale": 7.5,
    "sampler_name": "DPM++ 2M Karras",
    "width": 832,
    "height": 1216,
    "seed": -1,
    "note": "SDXL native resolution 1024×1024; 832×1216 provides 2:3 portrait at SDXL-compatible dimensions"
  }
}
```

### Midjourney v6

```json
{
  "midjourney_prompt": "polynesian female warrior holding obsidian spear, 85mm editorial portrait, afternoon overcast light, traditional tattoos koru patterns, leather ocean-worn armor, volcanic rock, Pacific island horizon, National Geographic photography style, slight color desaturation, medium shot --ar 2:3 --v 6.1 --style raw --quality 2",
  "_mj_notes": {
    "aspect_ratio": "--ar 2:3 for vertical portrait",
    "version": "--v 6.1 for photorealistic rendering",
    "style": "--style raw for minimal AI aesthetic processing",
    "quality": "--quality 2 for maximum generation time/detail"
  }
}
```

### DALL-E 3 (OpenAI)

```json
{
  "dalle3_configuration": {
    "prompt": "A photorealistic editorial portrait of a Polynesian female warrior in her late twenties, standing on volcanic rock with an obsidian-tipped spear. She has traditional koru tattoos on her forearms and shoulders, coral ornaments woven into her hair, and weathered leather armor. The lighting is natural afternoon overcast on a Pacific island, with a soft 3:1 key to fill ratio. The composition follows the rule of thirds with her face at the upper-left intersection, 85mm perspective compression. National Geographic editorial style photography, slightly desaturated color grade. Ocean horizon visible in background right third.",
    "size": "1024x1792",
    "quality": "hd",
    "style": "natural"
  }
}
```

---

## 11. ANTI-PATTERNS IN IMAGE PROMPTS

| Anti-Pattern | Why It Fails | Replacement |
|---|---|---|
| "ultra realistic 8K" | "8K" is a resolution, not a quality instruction; "ultra realistic" is an adjective, not a technique | Specify sampling, denoising, actual resolution target |
| "extremely detailed" | Detail distribution is a composition decision, not an on/off switch | Specify where detail should concentrate (face, armor edge, texture) |
| "beautiful lighting" | "Beautiful" is subjective and conveys nothing to a renderer | Specify key light direction, color temperature, fill ratio |
| "professional quality" | Meaningless without defining the professional standard | "National Geographic editorial standard: sharp focus, natural skin tones, real-location grounding" |
| "no background" | Usually doesn't work without additional configuration | Use specific background removal technique for the platform |

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
