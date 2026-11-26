# JSON Optimization Engine
## JSON PROMPT — FILE 16

> *Optimization is not compression. It is the removal of everything that does not serve the purpose, so that what remains serves it better.*

---

## 1. OPTIMIZATION PHILOSOPHY

The goal of JSON optimization is to maximize the signal-to-noise ratio.

**Signal:** Information that meaningfully guides the target system toward the intended output.
**Noise:** Information that does not affect the output, is redundant, or actively misleads.

A 50-line optimized JSON is almost always better than a 200-line unoptimized JSON.

---

## 2. READABILITY OPTIMIZATION

### Key Ordering Convention

Order keys within each object by:
1. Identifier fields first (`id`, `name`, `type`)
2. Primary specification fields second (the core parameters)
3. Secondary/optional fields third
4. Notes and metadata last (`_note`, `_assumption`, `_condition`)

```json
{
  "id": "ROOM-001",          // 1. identifier
  "name": "Master Bedroom",  // 1. identifier
  "type": "bedroom",         // 1. type
  "area_sqm": 35,            // 2. primary spec
  "ceiling_height_m": 3.2,   // 2. primary spec
  "ensuite": true,           // 2. primary spec
  "walk_in_wardrobe": true,  // 3. secondary/optional
  "balcony_area_sqm": 12,    // 3. secondary/optional
  "_note": "Master suite — premium finishes throughout" // 4. metadata
}
```

### Grouping for Readability

Group related parameters into sub-objects even when a flat structure would be valid. The cognitive grouping benefit exceeds the small cost of additional brackets.

---

## 3. REDUNDANCY ELIMINATION

### Type A: Identical Information in Two Fields

```json
// BEFORE: Redundant
{
  "image_format": "PNG",
  "output_file_extension": ".png",
  "file_type": "PNG image",
  "export_as": "PNG format"
}

// AFTER: Optimized
{
  "output_format": "PNG"
}
```

### Type B: Parent-Child Name Repetition

```json
// BEFORE: Parent name echoed in child keys
{
  "camera": {
    "camera_type": "DSLR",
    "camera_model": "Canon EOS",
    "camera_lens": "85mm prime"
  }
}

// AFTER: Optimized
{
  "camera": {
    "type": "DSLR",
    "model": "Canon EOS",
    "lens_mm": 85
  }
}
```

### Type C: Multiple Equivalent Quality Claims

```json
// BEFORE: Three ways of saying the same vague thing
{
  "quality": "ultra high quality",
  "detail_level": "extremely detailed",
  "render_fidelity": "maximum possible quality"
}

// AFTER: One specific technical specification
{
  "output_specification": {
    "resolution_px": [3840, 2160],
    "anti_aliasing": "FXAA",
    "denoiser": "enabled"
  }
}
```

### Type D: Unnecessary Negatives

```json
// BEFORE: Stating the obvious absent
{
  "blurriness": "none",
  "noise": "absent",
  "compression_artifacts": "not present",
  "distortion": "no distortion"
}

// AFTER: These are the default; just specify the positive quality target
{
  "output_quality": {
    "denoiser": "enabled",
    "compression": "lossless PNG"
  }
}
```

---

## 4. SEMANTIC DEDUPLICATION

Semantic deduplication identifies when two different-sounding keys express the same concept.

### Common Semantic Duplicates

| Field A | Field B | Resolution |
|---|---|---|
| `image_width` + `image_height` | `resolution` | Use `resolution_px: [width, height]` |
| `material_color` + `base_color` | Usually the same | Use `base_color` (PBR standard) |
| `character_name` + `name` | Usually the same | Use `name` at the character level |
| `room_area` + `floor_area` | Context-dependent | Clarify which surface is measured |
| `is_enabled` + `enabled` | Same boolean | Standardize to `is_enabled` |

---

## 5. KEY COMPRESSION

Compress key names that have become verbose without losing clarity.

| Verbose Key | Compressed Key | Acceptable? |
|---|---|---|
| `exterior_facade_primary_material` | `facade_material_primary` | Yes — reordered |
| `number_of_bedrooms` | `bedroom_count` | Yes — idiomatic |
| `maximum_number_of_vertices` | `vertex_count_max` | Yes — standard suffix |
| `camera_lens_focal_length_in_millimeters` | `focal_length_mm` | Yes — unit in name |
| `is_this_room_furnished` | `is_furnished` | Yes — context clear |
| `UV` | `UV` | Never compress — it's already the domain standard |

---

## 6. COMMENT-EQUIVALENT DOCUMENTATION

JSON does not support comments. Use these patterns for documentation within JSON.

### Pattern 1: `_note` field

```json
{
  "structural_system": "post-and-beam concrete frame",
  "_note_structural": "Structural spans assumed from visual reference only. Engage structural engineer before documentation."
}
```

### Pattern 2: `_assumption` field

```json
{
  "site_area_sqm": 2000,
  "_assumption_site_area": "Estimated from brief — 'large tropical plot.' Verify with site survey."
}
```

### Pattern 3: `description` field (most compatible with JSON Schema)

```json
{
  "ceiling_height_m": 3.5,
  "ceiling_height_m_description": "Clear height from FFL to FFC. 3.5m creates comfortable volume in tropical climate without excessive air-conditioning load."
}
```

### Pattern 4: Inline in string values (for simple cases)

```json
{
  "orientation": "north — assumed for solar optimization and Feng Shui compliance (verify on site)"
}
```

---

## 7. SIZE OPTIMIZATION FOR PRODUCTION SYSTEMS

When JSON will be transmitted over networks or stored in size-constrained systems:

### Technique 1: Remove documentation fields

Remove `_note`, `_assumption`, `description` fields from production versions. Maintain a documentation version and a production version.

### Technique 2: Minification

Production JSON is minified (no whitespace). Documentation JSON is pretty-printed.

```json
// Pretty-printed (documentation)
{
  "type": "directional",
  "direction": "left",
  "intensity": 1.0
}

// Minified (production)
{"type":"directional","direction":"left","intensity":1.0}
```

### Technique 3: Array of arrays for numeric data

For high-volume numeric data (animation keyframes, point clouds), use arrays of arrays instead of arrays of objects.

```json
// VERBOSE: Array of objects
{
  "keyframes": [
    {"frame": 0, "x": 0.0, "y": 0.0, "z": 0.0},
    {"frame": 10, "x": 1.5, "y": 0.0, "z": 0.0}
  ]
}

// COMPACT: Array of arrays with schema header
{
  "_keyframe_schema": ["frame", "x", "y", "z"],
  "keyframes": [
    [0, 0.0, 0.0, 0.0],
    [10, 1.5, 0.0, 0.0]
  ]
}
```

---

## 8. STRUCTURE NORMALIZATION

Normalization ensures the same type of data is always represented the same way, regardless of where it appears.

### Normalization Rule 1: Same structure for same type everywhere

If a character has an `equipment` object in one place and an `items` array in another context, standardize to one pattern.

### Normalization Rule 2: Consistent null handling

Decide whether missing optional values are:
- Absent (key not present) — preferred for cleanliness
- Null (key present, value null) — preferred when downstream system expects the key

Apply consistently throughout the entire document.

### Normalization Rule 3: Consistent date/time format

If dates appear in the JSON, choose one format and use it everywhere.
- Recommended: ISO 8601 (`"2024-07-15T14:30:00Z"`)
- Alternative for date-only: `"2024-07-15"`
- Never mix formats in the same document

---

## 9. BEFORE/AFTER OPTIMIZATION EXAMPLES

### Example 1: Image Generation

**Before (74 lines of noise):**
```json
{
  "image_description": "An ultra realistic hyper detailed photo of a beautiful stunning amazing wizard",
  "quality": "ultra maximum quality",
  "detail_level": "extreme detail",
  "realism": "ultra realistic photorealism",
  "sharpness": "sharp and clear",
  "no_blur": true,
  "no_noise": true,
  "no_artifacts": true,
  "beautiful": true,
  "stunning": true,
  "amazing": true,
  "professional_quality": true
}
```

**After (compact, specific, useful):**
```json
{
  "scene": {
    "subject": "elderly wizard, 70s, long silver beard, commanding presence",
    "setting": "candlelit stone library, floor-to-ceiling bookshelves, ancient manuscripts"
  },
  "camera": {
    "focal_length_mm": 85,
    "framing": "medium close-up, face and upper torso",
    "depth_of_field": "shallow — sharp on eyes, background softly resolved"
  },
  "lighting": {
    "primary": "warm candlelight from below-left, 1800K",
    "secondary": "cool moonlight through stone window, 6500K, 1:6 ratio to candlelight"
  },
  "style": "editorial fantasy portrait — Tolkien inspired, NOT generic stock art"
}
```

The "after" version contains 4x more actionable information in fewer lines.

---

### Example 2: Software Architecture

**Before (vague repetition):**
```json
{
  "system": "enterprise system",
  "quality": "enterprise grade",
  "scalability": "highly scalable",
  "performance": "high performance",
  "security": "secure",
  "reliability": "reliable"
}
```

**After (specific, testable):**
```json
{
  "system_identity": {
    "typology": "multi-tenant enterprise SaaS",
    "architecture_pattern": "event-driven microservices"
  },
  "non_functional_requirements": {
    "availability_slo": "99.9% uptime (8.7h downtime/year maximum)",
    "response_time_p95_ms": 200,
    "concurrent_users_target": 50000,
    "data_retention_years": 7,
    "recovery_point_objective_hours": 1,
    "recovery_time_objective_hours": 4
  },
  "security_requirements": {
    "authentication": "OAuth 2.0 + PKCE",
    "authorization": "RBAC with attribute-based override",
    "data_encryption_at_rest": "AES-256",
    "data_encryption_in_transit": "TLS 1.3 minimum"
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
