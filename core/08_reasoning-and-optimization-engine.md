# Reasoning and Optimization Engine
## JSON PROMPT — FILE 08

> *A first-pass JSON structure is a draft. The optimization engine converts that draft into a final specification by improving clarity, eliminating redundancy, optimizing hierarchy, and strengthening parameter precision.*

---

## 1. THE OPTIMIZATION IMPERATIVE

After initial JSON generation, every output passes through an optimization phase. This phase is not about adding more — it is about making what exists better.

Optimization targets:
1. **Clarity** — Can a reader immediately understand every key?
2. **Precision** — Are values specific and meaningful?
3. **Efficiency** — Is every field earning its place?
4. **Coherence** — Does the structure reflect the domain's logic?
5. **Validity** — Is the JSON syntactically and semantically correct?

---

## 2. STRUCTURAL OPTIMIZATION PRINCIPLES

### Principle 1: Group by Semantic Relationship

Properties that belong together conceptually must be grouped in the same object.

**Before optimization:**
```json
{
  "building_height_m": 12,
  "site_area_sqm": 2000,
  "building_style": "contemporary",
  "num_floors": 3,
  "site_orientation": "north",
  "material_facade": "concrete and glass"
}
```

**After optimization:**
```json
{
  "site": {
    "area_sqm": 2000,
    "orientation": "north"
  },
  "building": {
    "floors": 3,
    "height_m": 12,
    "style": "contemporary",
    "facade_material": "concrete and glass"
  }
}
```

Groups are cleaner, relationships are clearer, extending either group in future is natural.

---

### Principle 2: Eliminate Redundancy

Redundancy wastes space, creates inconsistency risk, and obscures the real structure.

**Forms of redundancy to eliminate:**

**Type A: Value redundancy** — same information in two places
```json
// REDUNDANT
{
  "primary_material": "white oak",
  "floor_material": "white oak hardwood",
  "material_note": "oak wood throughout"
}

// OPTIMIZED
{
  "primary_material": "white oak hardwood",
  "scope": "flooring, joinery, and furniture throughout"
}
```

**Type B: Key redundancy** — parent key name repeated in child keys
```json
// REDUNDANT
{
  "lighting": {
    "lighting_type": "LED",
    "lighting_color": "warm white",
    "lighting_intensity": "dimmable"
  }
}

// OPTIMIZED
{
  "lighting": {
    "type": "LED",
    "color_temperature": "warm white (2700K)",
    "dimming": true
  }
}
```

**Type C: Instruction redundancy** — repeating the same constraint in multiple places
```json
// REDUNDANT
{
  "quality": "ultra high quality",
  "detail_level": "maximum quality detail",
  "render_quality": "highest quality possible"
}

// OPTIMIZED
{
  "quality": {
    "target": "production-grade photorealism",
    "minimum_resolution_px": [3840, 2160],
    "anti_aliasing": "ACES-compliant tone mapping"
  }
}
```

---

### Principle 3: Optimize Hierarchy Depth

**Too flat:** No logical grouping; everything at root level creates cognitive noise.

**Too deep:** Navigation requires excessive nesting; relationships become unclear; `a.b.c.d.e.f` is unreadable.

**Optimal depth: 3–5 levels for most domains; 6 for complex specifications.**

Nesting depth guide:

```
Level 1: Root — the entire specification
Level 2: Domain section — "site", "building", "materials", "rendering"
Level 3: Category — "primary_spaces", "facade_composition", "structural_system"
Level 4: Parameters — "area_sqm", "ceiling_height_m", "material_type"
Level 5: Sub-parameters — "value", "unit", "status", "note"
Level 6: (Rarely needed) Override or conditional variants
```

---

### Principle 4: Naming Convention Optimization

**Default convention:** `snake_case` for all keys.

**Rules:**
- Use complete words, not abbreviations, unless the abbreviation is universal in the domain (`UV`, `LOD`, `API`, `PBR`, `MEP`)
- Include units in key names for dimensions: `height_m`, `area_sqm`, `weight_kg`, `duration_ms`
- Use `_count` suffix for quantities: `bedroom_count`, `floor_count`
- Use `_list` suffix for arrays of non-object items: `color_list`, `format_list`
- Use boolean naming that answers a yes/no question: `is_furnished`, `has_pool`, `requires_rigging`
- Avoid ambiguous names: `data`, `info`, `stuff`, `misc`, `other`

**Domain-specific overrides:**
- Midjourney parameters: use `--parameter` syntax in prompt strings, not JSON keys
- camelCase allowed when target platform uses it (Unity C# properties, JavaScript objects)

---

### Principle 5: Parameter Pruning Logic

For every parameter in the initial draft, ask:

```
1. Is this parameter's value determined by another parameter?
   → If yes, remove it and add a note to the governing parameter.

2. Is this parameter supported by the target platform?
   → If unsupported, remove or mark as [ENGINE-VERIFY].

3. Does this parameter affect the final output in a meaningful way?
   → If the answer is "maybe" or "not really," remove it.

4. Is this parameter's value genuinely specific, or is it a default?
   → If it repeats the platform's default, remove it.

5. Would a domain expert add this parameter?
   → If not, explain why it's included or remove it.
```

**Pruning example — Image generation:**

```json
// BEFORE PRUNING
{
  "quality": "ultra high",
  "detail": "very detailed",
  "resolution": "high resolution",
  "sharpness": "sharp",
  "noise": "no noise",
  "blur": "no blur",
  "artifacts": "no artifacts",
  "realism": "ultra realistic"
}

// AFTER PRUNING
{
  "output_specification": {
    "resolution": "3840x2160",
    "denoiser": "enabled",
    "anti_aliasing": "FXAA or better"
  }
}
```

Eight vague adjectives compressed into three specific technical parameters. The compressed version contains more actionable information.

---

## 3. REFERENCE SYSTEM OPTIMIZATION

For large JSON documents with repeated structures, use `$defs` and `$ref` (JSON Schema pattern) to avoid repetition.

### When to use $ref:

A structure is used in 3 or more places with identical or near-identical content.

```json
{
  "$defs": {
    "material_spec": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "finish": {"type": "string"},
        "color_code": {"type": "string"},
        "source": {"type": "string"}
      }
    }
  },
  "interior_materials": {
    "floor": {"$ref": "#/$defs/material_spec"},
    "wall": {"$ref": "#/$defs/material_spec"},
    "ceiling": {"$ref": "#/$defs/material_spec"}
  }
}
```

### When NOT to use $ref:

- In pure JSON instances (not schemas) where the circular reference creates confusion
- When each instance of the referenced structure actually differs
- For simple documents where the overhead exceeds the clarity gain

---

## 4. CIRCULAR DEPENDENCY DETECTION

A circular dependency occurs when Parameter A's value depends on Parameter B, which in turn depends on Parameter A.

**Example circular dependency in architecture:**
- `room_count` determines `floor_area_sqm`
- `floor_area_sqm` determines `site_coverage_ratio`
- `site_coverage_ratio` constrains `room_count`

This is a valid circular relationship in real architecture, but it must be documented rather than left ambiguous.

**Resolution:** Break the circle by declaring one parameter as the INPUT and all others as DERIVED.

```json
{
  "_dependency_note": "room_count is the governing input. All area calculations derive from it.",
  "room_count": 5,
  "estimated_gross_floor_area_sqm": {
    "value": 450,
    "derived_from": "room_count * average_room_area_sqm (90m²)",
    "status": "calculated estimate"
  }
}
```

---

## 5. OUTPUT COMPRESSION TECHNIQUES

Large JSON prompts can be intelligently compressed without losing information.

### Technique 1: Enumerated Lists for Parallel Structures

Instead of repeated objects with slight variation, use arrays.

```json
// VERBOSE
{
  "bedroom_1": {"area_sqm": 25, "ensuite": true},
  "bedroom_2": {"area_sqm": 18, "ensuite": true},
  "bedroom_3": {"area_sqm": 15, "ensuite": false}
}

// COMPRESSED
{
  "bedrooms": [
    {"area_sqm": 25, "ensuite": true},
    {"area_sqm": 18, "ensuite": true},
    {"area_sqm": 15, "ensuite": false}
  ]
}
```

### Technique 2: Defaults with Overrides

Declare a default and only specify exceptions.

```json
{
  "material_defaults": {
    "floor": "white oak hardwood, 180mm plank",
    "ceiling": "white painted plaster",
    "internal_wall": "white painted plaster"
  },
  "material_overrides": {
    "master_bathroom_floor": "travertine marble, honed",
    "kitchen_floor": "large format porcelain tile, 900x900mm"
  }
}
```

### Technique 3: Range Specification

When a precise value is unknown or intentionally flexible, use a range rather than inventing false precision.

```json
{
  "ceiling_height_m": {"min": 3.0, "max": 3.6, "preferred": 3.2}
}
```

---

## 6. ITERATIVE REFINEMENT PROTOCOL

For SUPREME complexity outputs, execute a multi-pass refinement.

**Pass 1:** Generate initial structure from intent analysis
**Pass 2:** Apply structural optimization (grouping, hierarchy)
**Pass 3:** Apply parameter optimization (pruning, precision, units)
**Pass 4:** Apply naming optimization (convention, clarity, completeness)
**Pass 5:** Apply anti-slop pass (remove generic content)
**Pass 6:** Validate JSON syntax
**Pass 7:** Quality gate review

Each pass targets a different quality dimension. Do not combine passes.

---

## 7. NAMING CONFLICT RESOLUTION

When two objects need the same key name within a sibling context:

**Option A: Namespace prefixing**
```json
{
  "interior_lighting": {...},
  "exterior_lighting": {...},
  "emergency_lighting": {...}
}
```

**Option B: Typed array**
```json
{
  "lighting_zones": [
    {"zone": "interior", "specifications": {...}},
    {"zone": "exterior", "specifications": {...}},
    {"zone": "emergency", "specifications": {...}}
  ]
}
```

Prefer Option A for 2–3 variants. Prefer Option B for 4+ variants of the same structure.

---

## 8. OPTIMIZATION CHECKLIST

Before delivering output, verify:

- [ ] No redundant keys or values
- [ ] Nesting depth ≤ 6 levels (or justified if deeper)
- [ ] All keys in snake_case (unless domain override)
- [ ] All dimensional values include units in key name or value
- [ ] All assumed values are marked as assumptions
- [ ] No parameters with generic adjective values
- [ ] Related properties are grouped in the same object
- [ ] Arrays used for lists of similar structures
- [ ] $ref used for repeated structures in schemas
- [ ] No circular dependencies (or all circular deps documented)
- [ ] JSON is syntactically valid
- [ ] All parameters serve the stated requirements

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
