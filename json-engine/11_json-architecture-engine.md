# JSON Architecture Engine
## JSON PROMPT — FILE 11

> *JSON is not text between brackets. It is an information architecture medium — and designing a JSON structure demands the same discipline as designing a database schema or a system architecture.*

---

## 1. JSON AS INFORMATION ARCHITECTURE

Before writing a single key, the JSON architect must answer:

1. What are the primary entities in this specification?
2. What are the relationships between those entities?
3. What is the most natural grouping that reflects domain logic?
4. How deep should the hierarchy go?
5. Where does arrays vs objects serve better?
6. What will be read frequently vs rarely?
7. What will be modified over the specification's lifecycle?
8. What external systems will consume this JSON?

These are architecture questions, not formatting questions.

---

## 2. STRUCTURAL PATTERN LIBRARY

### Pattern 1: FLAT STRUCTURE

**When to use:** Small specifications with 10 or fewer top-level properties; single-domain, single-object specs.

```json
{
  "subject": "golden retriever, adult, sitting",
  "setting": "autumn park, fallen leaves",
  "lighting": "golden hour backlight",
  "camera": "35mm lens, f/2.0, eye-level",
  "style": "editorial photography"
}
```

Advantages: Simple, quick to read, low cognitive load
Disadvantages: Does not scale; becomes unreadable above ~15 properties

---

### Pattern 2: DOMAIN-HIERARCHICAL STRUCTURE

**When to use:** Medium complexity specifications with 2–5 distinct domain areas.

```json
{
  "scene": {
    "subject": {},
    "environment": {},
    "atmosphere": {}
  },
  "camera": {
    "type": "",
    "focal_length_mm": 0,
    "aperture": "",
    "composition": {}
  },
  "lighting": {
    "key": {},
    "fill": {},
    "ambient": {}
  },
  "output": {
    "resolution": [],
    "format": "",
    "color_space": ""
  }
}
```

Advantages: Clear domain separation; easy to extend; readable
Disadvantages: Requires knowing domain vocabulary

---

### Pattern 3: LIFECYCLE-HIERARCHICAL STRUCTURE

**When to use:** Software systems, production pipelines, multi-stage processes.

```json
{
  "definition": {
    "requirements": [],
    "constraints": [],
    "objectives": []
  },
  "design": {
    "architecture": {},
    "data_model": {},
    "api_specification": {}
  },
  "implementation": {
    "frontend": {},
    "backend": {},
    "database": {},
    "infrastructure": {}
  },
  "operations": {
    "deployment": {},
    "monitoring": {},
    "maintenance": {}
  },
  "validation": {
    "testing_strategy": {},
    "acceptance_criteria": []
  }
}
```

Advantages: Mirrors real development lifecycle; clear progression
Disadvantages: Heavy for small specs; not appropriate for creative domains

---

### Pattern 4: ENTITY-RELATIONSHIP STRUCTURE

**When to use:** Game designs, complex architectural programs, database models.

```json
{
  "entities": {
    "characters": [],
    "locations": [],
    "items": [],
    "quests": []
  },
  "relationships": {
    "character_location": "character has current_location reference",
    "quest_reward": "quest grants items on completion"
  },
  "rules": {
    "mechanics": [],
    "constraints": []
  }
}
```

Advantages: Explicitly models domain relationships; supports complex interdependencies
Disadvantages: Requires understanding of relational modeling concepts

---

### Pattern 5: LAYERED SPECIFICATION STRUCTURE

**When to use:** Architectural projects, complex multi-system specifications.

```json
{
  "project_identity": {},
  "site_layer": {},
  "structural_layer": {},
  "spatial_layer": {},
  "material_layer": {},
  "systems_layer": {},
  "presentation_layer": {},
  "metadata": {}
}
```

Advantages: Maps perfectly to architectural and engineering disciplines; each layer corresponds to a production deliverable
Disadvantages: May feel over-structured for smaller projects

---

### Pattern 6: MASTER-DETAIL STRUCTURE

**When to use:** Collections of similar items (product catalog, character roster, room schedule).

```json
{
  "defaults": {
    "ceiling_height_m": 3.0,
    "floor_finish": "polished concrete",
    "lighting_type": "LED recessed"
  },
  "rooms": [
    {
      "id": "LR-001",
      "name": "Living Room",
      "area_sqm": 65,
      "overrides": {
        "ceiling_height_m": 4.5,
        "floor_finish": "white oak hardwood"
      }
    },
    {
      "id": "DR-001",
      "name": "Dining Room",
      "area_sqm": 35
    }
  ]
}
```

Advantages: DRY principle; override pattern eliminates repetition; easy to compare items
Disadvantages: Requires understanding of inheritance-by-override pattern

---

## 3. OBJECT GROUPING STRATEGIES

### Grouping by Function

Best for: Architecture, software systems

Group properties based on what function or role they serve in the system.

```json
{
  "identity": { /* what this thing is */ },
  "spatial_organization": { /* how space is arranged */ },
  "structural_system": { /* how it's held up */ },
  "environmental_systems": { /* MEP, climate, lighting */ },
  "materials_and_finishes": { /* what surfaces are made of */ },
  "visualization": { /* how to represent it visually */ }
}
```

### Grouping by Lifecycle

Best for: Software development, production pipelines

Group properties by when in the project lifecycle they are relevant.

### Grouping by Domain

Best for: Multi-domain projects

Group properties by which specialist discipline owns them.

```json
{
  "architecture_domain": { /* spatial, structural */ },
  "interior_design_domain": { /* materials, furniture */ },
  "landscape_domain": { /* outdoor, planting */ },
  "visualization_domain": { /* rendering, photography */ }
}
```

### Grouping by Dependency

Best for: Complex technical systems

Group properties based on what they depend on or what depends on them.

```json
{
  "independent_parameters": { /* can be set freely */ },
  "derived_parameters": { /* calculated from independent */ },
  "constrained_parameters": { /* bounded by other values */ }
}
```

---

## 4. ROOT KEY DESIGN PHILOSOPHY

The root-level keys of a JSON document set the reader's mental model for everything that follows.

**Principles for root key design:**

1. **Self-documenting** — a reader should understand the entire structure from the root keys alone
2. **Exhaustive coverage** — every significant domain area should have a root key
3. **Non-overlapping** — root keys should be mutually exclusive in scope
4. **Stable** — root keys should not need to change as the specification evolves
5. **Ordered by importance** — most important or most-read sections appear first

**Common root key patterns by domain:**

| Domain | Typical Root Keys |
|---|---|
| Image Generation | `scene`, `camera`, `lighting`, `style`, `output`, `negative_constraints` |
| Architecture | `project_identity`, `site`, `building`, `spaces`, `materials`, `systems`, `visualization` |
| 3D Model | `asset_identity`, `geometry`, `topology`, `uv_mapping`, `materials`, `rigging`, `export` |
| Software | `system_overview`, `architecture`, `frontend`, `backend`, `database`, `security`, `infrastructure`, `testing` |
| Game World | `world_identity`, `geography`, `factions`, `characters`, `quests`, `mechanics`, `progression`, `assets` |

---

## 5. SEMANTIC KEY NAMING SYSTEM

### Primary Rules

**Rule 1: snake_case by default**
`ceiling_height_m`, `floor_area_sqm`, `camera_focal_length_mm`

**Rule 2: Include unit in key name for all dimensional values**
- `height_m` not `height`
- `area_sqm` not `area`
- `weight_kg` not `weight`
- `duration_ms` not `duration`
- `temperature_k` not `temperature`
- `angle_degrees` not `angle`

**Rule 3: Use count suffix for quantities**
- `bedroom_count` not `bedrooms` (integer clarity)
- `floor_count` not `floors`
- `polygon_count` not `polygons`

**Rule 4: Use boolean naming that answers yes/no**
- `is_furnished` not `furnished`
- `has_pool` not `pool` (when boolean)
- `requires_rigging` not `rigging`
- `enable_occlusion` not `occlusion`

**Rule 5: Avoid ambiguous abbreviations**
Allowed: `LOD`, `UV`, `API`, `PBR`, `MEP`, `FPS` (universal domain standards)
Avoid: `sz`, `cfg`, `val`, `info`, `misc`, `data` (unclear)

**Rule 6: Arrays use plural nouns**
- `materials` not `material` for arrays
- `floors` not `floor` for arrays
- `characters` not `character` for arrays

**Rule 7: Objects use singular nouns**
- `material_specification` not `materials_specification`
- `rendering_configuration` not `renderings_configuration`

---

## 6. ARRAY vs OBJECT DECISION LOGIC

| Use ARRAY when | Use OBJECT when |
|---|---|
| Items are homogeneous (same structure) | Items have different named properties |
| Order matters | Order does not matter |
| Number of items may change | Properties are fixed |
| Items can be added or removed | Properties are defined in advance |
| Items are instances of a type | Properties are characteristics |

**Examples:**
```json
{
  // ARRAY — homogeneous characters in a roster
  "characters": [
    {"id": "C001", "name": "Lyra", "class": "Mage"},
    {"id": "C002", "name": "Dorn", "class": "Warrior"}
  ],

  // OBJECT — named lighting setup
  "lighting": {
    "key": {"direction": "left", "intensity": 1.0},
    "fill": {"direction": "right", "intensity": 0.25},
    "rim": {"direction": "back", "intensity": 0.5}
  }
}
```

---

## 7. METADATA HEADER DESIGN

For PROFESSIONAL complexity and above, include a metadata header.

```json
{
  "_meta": {
    "schema": "json-prompt-schema-v2",
    "version": "1.0.0",
    "domain": "architecture",
    "complexity_level": "ADVANCED",
    "generated_by": "JSON PROMPT v2.0.0",
    "created_date": "2024",
    "language": "en",
    "units": "metric (SI)",
    "coordinate_system": "right-handed, Z-up (unless noted)",
    "status": "draft — not for construction",
    "assumptions_present": true
  }
}
```

---

## 8. VERSION AND SCHEMA IDENTIFICATION

For JSON that will be managed over time:

```json
{
  "$schema": "https://vcadeveloper.com/schemas/json-prompt/v2/architecture.json",
  "_version": {
    "specification": "1.0.0",
    "last_modified": "2024",
    "change_summary": "Initial specification"
  }
}
```

For generic JSON without a formal schema:
```json
{
  "_schema_note": "JSON PROMPT v2.0.0 — no formal validation schema registered"
}
```

---

## 9. RELATIONSHIP REPRESENTATION PATTERNS

### Direct embedding (small related objects)

```json
{
  "character": {
    "name": "Lyra Stormwind",
    "equipment": {
      "primary_weapon": {"type": "staff", "material": "enchanted oak"},
      "armor": {"type": "mage robe", "enchantment": "mana regeneration"}
    }
  }
}
```

### ID references (large related objects)

```json
{
  "character": {
    "id": "CHAR-001",
    "name": "Lyra Stormwind",
    "equipment_ref": ["ITEM-042", "ITEM-087"]
  },
  "items": [
    {"id": "ITEM-042", "name": "Staff of Storms"},
    {"id": "ITEM-087", "name": "Robe of the Arcane"}
  ]
}
```

### Relationship tables (many-to-many)

```json
{
  "character_quest_relationships": [
    {"character_id": "CHAR-001", "quest_id": "QST-012", "role": "protagonist"},
    {"character_id": "CHAR-002", "quest_id": "QST-012", "role": "antagonist"}
  ]
}
```

---

## 10. CROSS-REFERENCE ARCHITECTURE

When a JSON document must reference external documents:

```json
{
  "external_references": {
    "site_survey": {
      "document": "site_survey_report_2024.pdf",
      "source": "licensed surveyor",
      "relevance": "confirms site boundaries and topography used in this specification"
    },
    "structural_engineering": {
      "document": "pending — structural engineer appointment required",
      "note": "structural calculations in this specification are conceptual only"
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
