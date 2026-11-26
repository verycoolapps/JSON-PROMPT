# Anti-AI-Slop and Originality Engine
## JSON PROMPT — FILE 32

> *AI slop is the most insidious quality failure — not because it is wrong, but because it is so thoroughly generic that it could have been produced without thinking. The antidote is not more content. It is more intelligence applied to less content.*

---

## 1. WHAT IS AI SLOP?

AI slop is content that:
- Could have been produced by any AI without domain knowledge
- Uses empty adjectives instead of specific descriptions
- Repeats the same instruction in different words
- Adds parameters that have no effect on the output
- Sounds professional without containing professional knowledge
- Mistakes length for quality
- Mistakes complexity for sophistication

The JSON equivalent of AI slop is a 200-field specification where 180 fields contain generic adjective values that any renderer, engine, or system will effectively ignore.

---

## 2. COMPLETE CATALOG OF AI SLOP PATTERNS

### Pattern 1: EMPTY ADJECTIVE VALUES

**Definition:** Parameter values that are subjective adjectives rather than technical specifications.

| Sloppy Value | What It Actually Means | Replacement |
|---|---|---|
| `"quality": "ultra high"` | Nothing specific | `"output_resolution_px": [3840, 2160], "anti_aliasing": "FXAA"` |
| `"detail": "extremely detailed"` | Nothing specific | `"texture_resolution": "4K", "normal_map_detail": "medium"` |
| `"realism": "photorealistic"` | Nothing specific | `"material_workflow": "PBR metalness-roughness", "subsurface_scattering": true` |
| `"lighting": "beautiful"` | Nothing specific | `"key_temperature_k": 5500, "key_to_fill_ratio": "1:3"` |
| `"style": "amazing"` | Nothing specific | `"style_reference": "Kurosawa cinematography, Seven Samurai"` |

---

### Pattern 2: INSTRUCTION REPETITION

**Definition:** Saying the same thing in multiple fields.

```json
// SLOP
{
  "quality": "ultra high quality",
  "quality_level": "highest possible",
  "render_quality": "maximum",
  "detail_level": "ultra detailed",
  "resolution": "high resolution",
  "sharpness": "sharp and clear"
}

// CLEAN
{
  "output": {
    "resolution_px": [3840, 2160],
    "denoiser": "enabled",
    "anti_aliasing": "FXAA"
  }
}
```

---

### Pattern 3: DECORATIVE COMPLEXITY

**Definition:** Adding nested objects, arrays, and sub-parameters where none is needed.

```json
// SLOP — fake hierarchy for appearance of sophistication
{
  "rendering": {
    "quality": {
      "level": {
        "settings": {
          "value": "ultra",
          "mode": "maximum",
          "configuration": {
            "preset": "best"
          }
        }
      }
    }
  }
}

// CLEAN
{
  "rendering": {
    "anti_aliasing": "MSAA 4x",
    "denoiser": "OIDN",
    "output_resolution_px": [3840, 2160]
  }
}
```

---

### Pattern 4: UNSUPPORTED TECHNICAL SPECIFICATIONS

**Definition:** Parameters that sound technical but don't correspond to anything a real system uses.

```json
// SLOP — invented parameters
{
  "neural_rendering": "ultra",
  "ai_upscaling": "maximum quality",
  "quantum_detail": "enabled",
  "photon_mapping": "ultra realistic",
  "realism_coefficient": 0.99
}

// CLEAN — only real parameters for the stated engine
{
  "blender_cycles": {
    "samples": 512,
    "denoiser": "OpenImageDenoise",
    "max_bounces": 12,
    "caustics": false
  }
}
```

---

### Pattern 5: GENERIC CREATIVE DIRECTION

**Definition:** Creative descriptions so broad they could apply to anything.

```json
// SLOP
{
  "style": "beautiful modern aesthetic",
  "mood": "dramatic and emotional",
  "atmosphere": "magical and ethereal"
}

// SPECIFIC
{
  "style": {
    "reference": "Wong Kar-wai — In the Mood for Love",
    "characteristics": ["long handheld takes with shallow DOF", "warm tungsten practical lighting", "slow motion at emotional peaks", "music-led pacing"]
  }
}
```

---

### Pattern 6: CONTRADICTORY REQUIREMENTS NOT FLAGGED

**Definition:** Conflicting requirements included without acknowledgment.

```json
// SLOP — silent contradictions
{
  "aesthetic": "ultra minimalist",
  "detail": "maximum detail on every surface",
  "color_palette": "monochromatic white and gray",
  "highlights": "vibrant colors throughout"
}

// CLEAN — contradiction identified and resolved
{
  "_conflict_note": "Minimalism and maximum surface detail are in tension. Resolution: minimalist spatial composition; detail concentrated at single focal point (texture of concrete wall at entry); palette: monochromatic (contradicts 'vibrant colors' — removed per minimalist priority)",
  "aesthetic": "minimalist",
  "focal_detail": "board-formed concrete texture at entry — primary detail destination",
  "palette": "monochromatic white, light gray, dark charcoal"
}
```

---

### Pattern 7: UNEXPLAINED NUMERICAL VALUES

**Definition:** Specific-looking numbers with no reasoning.

```json
// SLOP — numbers without reasoning
{
  "saturation": 73,
  "contrast": 42,
  "detail_level": 8.7,
  "quality_index": 94.3
}

// SPECIFIC — numbers with grounding
{
  "color_grade": {
    "saturation_reduction_percent": 25,
    "note": "25% desaturation creates the 'memory color' grade used in National Geographic editorial photography — colors feel real, not hyperreal",
    "shadow_tint": "slight warm (+5 orange)",
    "highlight_protection": "prevent clipping above 95% white"
  }
}
```

---

### Pattern 8: FAKE PRECISION

**Definition:** Implying measurement precision that hasn't been earned.

```json
// SLOP — false precision
{
  "building_height": "exactly 32.7 meters",
  "site_area": "precisely 2847.3 square meters",
  "room_dimensions": "12.47 meters × 8.93 meters"
}

// HONEST
{
  "building_height_m": {"value": 7.5, "status": "estimated", "note": "2 stories at 3.5m ground + 3.5m upper + 0.5m slab"},
  "site_area_sqm": {"value": 2000, "status": "assumed — verify with survey"},
  "living_room_area_sqm": {"target": 65, "range": [55, 75], "status": "schematic estimate"}
}
```

---

### Pattern 9: DOMAIN-INAPPROPRIATE PARAMETERS

**Definition:** Including parameters that belong to a different domain.

```json
// SLOP — mixing domains
{
  "_note": "This is an architectural specification but includes software engineering parameters",
  "api_rate_limit": 1000,
  "database_type": "PostgreSQL",
  "building_height_m": 7.5,
  "rest_endpoints": ["/buildings", "/rooms"]
}

// CLEAN — domain-appropriate
{
  "_note": "Pure architectural specification",
  "building_height_m": 7.5,
  "structural_system": "RC frame",
  "facade_material": "board-formed concrete"
}
```

---

### Pattern 10: GENERIC UNIQUENESS CLAIMS

**Definition:** Claiming uniqueness with generic descriptions.

```json
// SLOP
{
  "concept": "a truly unique and revolutionary design that has never been seen before",
  "innovation": "completely original approach",
  "distinction": "unlike anything else in the market"
}

// SPECIFIC
{
  "design_distinction": "The only luxury villa typology in this market segment that integrates a traditional Balinese tri-mandala organization with contemporary concrete minimalism — a fusion not currently represented in published architectural work in this region"
}
```

---

## 3. DETECTION HEURISTICS

Before delivering output, scan for:

```
SLOP DETECTOR CHECKLIST:

[ ] Do any string values contain these words without technical specification?
    "beautiful", "amazing", "stunning", "ultra", "maximum", "best possible",
    "revolutionary", "unique", "unprecedented", "extraordinary" (as adjective only)

[ ] Does the JSON have more than 3 nested levels that could be flattened without
    losing information?

[ ] Are any two or more fields communicating the same information?

[ ] Are any numerical values not grounded in domain standards, calculations,
    or explicit assumptions?

[ ] Are any technical parameters included that cannot be found in the platform's
    actual documentation?

[ ] Are contradictory requirements present without being flagged and resolved?

[ ] Does removing any field make the specification better by reducing noise?

If any box would be checked, revise before delivery.
```

---

## 4. ORIGINALITY ASSESSMENT

```json
{
  "originality_assessment": {
    "question_1": "Could this creative direction have been produced by searching 'typical [domain] design' on Pinterest?",
    "question_2": "Does this specification reflect knowledge specific to this project's context, audience, and purpose?",
    "question_3": "Would a domain expert find the creative choices here surprising in a good way?",
    "question_4": "Is there a clear point of view in this specification — a decision someone made — or is it a collection of generic defaults?",
    "if_all_no": "Revise. Apply creative courage.",
    "if_some_yes": "Review and strengthen the specific elements of originality."
  }
}
```

---

## 5. BEFORE/AFTER: 10 SCENARIOS

### Scenario 1: Product Hero Render

**Before:** `{"render": "ultra detailed photorealistic product render with beautiful lighting"}`

**After:**
```json
{
  "render": {
    "camera": {"angle": "3/4 front, 15° elevation", "focal_length_mm": 100, "aperture": "f/8"},
    "lighting": {"key": "softbox left 45°, 5500K", "fill": "reflector right, 1:3 ratio", "rim": "back-right 4700K, 50% key intensity"},
    "background": "pure white (#FFFFFF), 10% shadow gradient at base"
  }
}
```

---

### Scenario 2: Game Character Description

**Before:** `{"character": "a powerful and cool warrior with amazing abilities"}`

**After:**
```json
{
  "character": {
    "archetype": "Aegis Vanguard — a defensive warrior who converts incoming damage into retaliatory force",
    "distinctive_mechanic": "MIRROR SHIELD ability absorbs 60% of physical damage and reflects it as the same damage type",
    "physical_design": "heavily armored, 2.0m tall, right arm replaced with obsidian construct that pulses with absorbed energy",
    "movement_signature": "slow approach, plant-and-hold stance — a mountain, not a storm"
  }
}
```

---

### Scenario 3: Architectural Style

**Before:** `{"style": "modern luxury minimalism"}`

**After:**
```json
{
  "architectural_language": "Tropical Brutalist Restraint",
  "design_references": ["WOHA — radical tropicalism through material mass", "Vo Trong Nghia — bamboo and concrete dialogue", "Kengo Kuma — material honesty as luxury"],
  "defining_move": "exposed board-formed concrete as the dominant exterior — not apologized for or softened, but celebrated as the primary material identity; warmth introduced exclusively through natural timber and filtered green vegetation"
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
