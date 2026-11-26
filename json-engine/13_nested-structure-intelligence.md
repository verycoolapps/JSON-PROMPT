# Nested Structure Intelligence
## JSON PROMPT — FILE 13

> *Nesting without purpose is complexity for its own sake. Nesting with purpose creates a mental model that mirrors the domain's real organization.*

---

## 1. THE NESTING DEPTH RULE

**Default maximum: 5 levels of nesting.**

Beyond 5 levels, the cognitive cost of navigation exceeds the organizational benefit for most human readers.

```
Level 1: Root document
Level 2: Domain sections
Level 3: Category within domain
Level 4: Individual specification
Level 5: Sub-specification or override
---
Level 6+: Requires explicit justification
```

### When depth > 5 is justified:

- Schema `$defs` with deeply nested type composition
- Spatial hierarchies in architecture (building > floor > zone > room > element)
- Complex game world hierarchies (world > region > dungeon > chamber > encounter > wave > enemy)
- Complex organizational taxonomies where flattening would lose information

### How to manage deep hierarchies without deep nesting:

Break the deep hierarchy into multiple related JSON documents. The root document holds the top levels; specialist documents extend each branch.

---

## 2. OPTIMAL NESTING DEPTH BY DOMAIN

| Domain | Recommended Max Depth | Reason |
|---|---|---|
| Image Generation | 4 | Creative spec; human-readable priority |
| Architecture | 5–6 | Building hierarchy has natural depth |
| 3D Modeling | 5 | Asset spec with material and rig sub-trees |
| Animation | 4 | Timeline and shot hierarchy rarely deeper |
| Software Engineering | 5–6 | System > service > module > component > function |
| Game Development | 6 | World > region > level > zone > encounter > entity |
| Product Design | 4 | Product > component > part > specification |
| Branding | 3–4 | Identity > system > application |

---

## 3. OBJECT GROUPING LOGIC

### When to group into a new object:

Create a new object when 3 or more properties belong to the same conceptual unit.

**Before grouping:**
```json
{
  "camera_type": "DSLR",
  "camera_focal_length_mm": 85,
  "camera_aperture": "f/1.8",
  "camera_iso": 400,
  "camera_shutter_speed": "1/250s",
  "lighting_key_direction": "left",
  "lighting_key_intensity": 1.0,
  "lighting_fill_ratio": "1:3"
}
```

**After grouping:**
```json
{
  "camera": {
    "type": "DSLR",
    "focal_length_mm": 85,
    "aperture": "f/1.8",
    "iso": 400,
    "shutter_speed": "1/250s"
  },
  "lighting": {
    "key": {
      "direction": "left",
      "intensity": 1.0
    },
    "fill_to_key_ratio": "1:3"
  }
}
```

The grouped version is not only more readable — it makes extension natural (add more camera properties under `camera`; add more light types under `lighting`).

---

## 4. ARRAY ITEM STRUCTURE STANDARDS

Arrays must have consistent item structure. Every item in an array should have the same properties (or a documented variation pattern).

### Type 1: Homogeneous arrays (all items identical structure)

```json
{
  "materials": [
    {"name": "white oak", "finish": "natural oil", "application": "flooring"},
    {"name": "travertine", "finish": "honed", "application": "bathroom floor"},
    {"name": "white plaster", "finish": "smooth painted", "application": "walls"}
  ]
}
```

### Type 2: Typed arrays (items vary by type field)

```json
{
  "light_sources": [
    {
      "type": "directional",
      "direction": "top-left",
      "color_temperature_k": 5500,
      "intensity": 1.0
    },
    {
      "type": "point",
      "position": {"x": 2.5, "y": 1.8, "z": 3.0},
      "radius_m": 0.1,
      "color_temperature_k": 2700,
      "intensity": 0.4
    }
  ]
}
```

### Type 3: Minimal reference arrays (ID-only, details elsewhere)

```json
{
  "equipped_items": ["ITEM-042", "ITEM-087", "ITEM-156"]
}
```

---

## 5. POLYMORPHIC OBJECT HANDLING

When different types of objects share the same parent container, use a `type` discriminator field.

**Pattern:**

```json
{
  "scene_elements": [
    {
      "type": "character",
      "id": "CHAR-001",
      "name": "Lyra Stormwind",
      "position": {"x": 0, "y": 0, "z": 0},
      "class": "mage",
      "level": 15
    },
    {
      "type": "environment_prop",
      "id": "PROP-042",
      "mesh_ref": "ancient_oak_tree_v2",
      "position": {"x": 5.3, "y": 0, "z": -2.1},
      "scale": 1.2
    },
    {
      "type": "light",
      "id": "LIGHT-001",
      "light_type": "directional",
      "direction": {"x": -0.5, "y": -0.8, "z": 0.3},
      "color_temperature_k": 5500
    }
  ]
}
```

The `type` field acts as a discriminator, enabling code to process each element type appropriately.

---

## 6. FLATTENING vs NESTING TRADE-OFF ANALYSIS

### When FLAT is better:

1. The properties being grouped would not be reused or extended
2. The grouping is arbitrary (no meaningful domain relationship)
3. The document is small (< 20 total properties)
4. The consumer of the JSON is a simple parser, not a human

### When NESTED is better:

1. Properties belong to a coherent conceptual unit (all camera properties belong to `camera`)
2. The group may need to appear multiple times (instances in an array)
3. The group may need to be extended with additional properties
4. Nesting reflects the real-world hierarchy of the domain
5. A team will work on different sections simultaneously

### The nesting cost function:

Each additional level of nesting adds:
- ~1 cognitive step to navigate
- ~1 character of additional indentation
- ~1 additional curly bracket pair in the code path

The benefit of nesting must exceed this cost. If grouping 2 properties into a new object, the benefit must be clear (reuse, extension, semantic clarity). If grouping 8 properties, the benefit is almost always clear.

---

## 7. KEY RELATIONSHIP TYPES

### Parent-Child (Composition)

The child cannot exist without the parent. The child is owned by the parent.

```json
{
  "building": {           // parent
    "entrance_lobby": {}  // child — owned by building
  }
}
```

### Sibling (Peer)

Properties at the same level are semantically parallel. They should be in the same parent object.

```json
{
  "living_room": {...},   // sibling
  "dining_room": {...},   // sibling
  "kitchen": {...}        // sibling
}
```

### Reference (Association)

One object points to another. The referenced object has independent existence.

```json
{
  "character": {
    "id": "CHAR-001",
    "equipment_ref": ["ITEM-042", "ITEM-087"]  // reference — items exist independently
  }
}
```

### Aggregation

A collection of items that have independent existence but are grouped for context.

```json
{
  "scene_characters": ["CHAR-001", "CHAR-002", "CHAR-003"]
  // characters exist in the characters catalog; this is a contextual grouping
}
```

---

## 8. CIRCULAR REFERENCE HANDLING IN INSTANCES

JSON does not support circular references in pure instances (only in schemas via `$recursiveRef`).

When the domain has circular relationships (a character equips an item that is used by a character), break the circle using IDs.

**Wrong (creates circular reference):**
```json
{
  "character": {
    "name": "Lyra",
    "equipped": {
      "item": {
        "name": "Staff of Storms",
        "wielder": "CIRCULAR REFERENCE TO character"
      }
    }
  }
}
```

**Correct (ID-based references):**
```json
{
  "characters": [
    {"id": "CHAR-001", "name": "Lyra", "equipped_item_ids": ["ITEM-042"]}
  ],
  "items": [
    {"id": "ITEM-042", "name": "Staff of Storms", "wielder_id": "CHAR-001"}
  ]
}
```

---

## 9. DEEP MERGE STRATEGY

When a base specification must be extended or overridden without full replacement:

```json
{
  "base_specification": {
    "note": "This block defines defaults for all rooms",
    "ceiling_height_m": 3.0,
    "floor_finish": "polished concrete",
    "lighting": {"type": "LED", "color_temperature_k": 3000, "dimming": true}
  },
  "room_overrides": [
    {
      "room_id": "MASTER_BEDROOM",
      "overrides": {
        "floor_finish": "white oak hardwood",
        "lighting": {"color_temperature_k": 2700}
      },
      "merge_strategy": "deep_merge",
      "note": "Only listed properties are overridden; unspecified properties inherit from base_specification"
    }
  ]
}
```

---

## 10. NESTING EXAMPLES ACROSS DOMAINS

### Architecture (5 levels appropriate)

```json
{
  "building": {                              // Level 2
    "floors": [
      {
        "level": "ground",                   // Level 3
        "zones": [
          {
            "zone_id": "PUBLIC",             // Level 4
            "spaces": [
              {
                "room": "entrance_lobby",    // Level 5
                "area_sqm": 45
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### Software (4 levels for most APIs)

```json
{
  "api": {                                   // Level 2
    "endpoints": [
      {
        "path": "/users/{id}",              // Level 3
        "methods": {
          "GET": {                           // Level 4
            "authentication": "required",
            "response_schema": "UserObject"
          }
        }
      }
    ]
  }
}
```

### Image Generation (3–4 levels optimal)

```json
{
  "scene": {                                 // Level 2
    "subject": {                             // Level 3
      "primary": "samurai warrior",
      "expression": "serene focus"           // Level 4
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
