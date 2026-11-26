# Schema Engineering
## JSON PROMPT — FILE 12

> *A JSON instance is a snapshot. A JSON Schema is the law that governs all valid snapshots. When you need a reusable, validatable specification — you need a schema.*

---

## 1. WHEN TO GENERATE JSON SCHEMA

Generate a JSON Schema (Mode C output) when:
- The JSON structure will be reused as a template
- The output will be validated programmatically
- Multiple teams will produce instances of the same structure
- The specification will evolve over time and versioning is needed
- API contracts require formal type definitions

Do NOT generate a schema when:
- The request is for a one-off JSON prompt
- The user asked for PURE JSON (Mode A)
- Schema overhead would exceed the value it provides
- The JSON is a creative brief consumed by humans, not machines

---

## 2. JSON SCHEMA DRAFT SELECTION

JSON Schema has multiple draft versions. Select the appropriate draft based on project needs.

| Draft | Released | Use When |
|---|---|---|
| Draft-07 | 2018 | Maximum compatibility; most tools support it; default for older systems |
| 2019-09 | 2019 | Need `$recursiveRef`, improved `$defs`, richer validation keywords |
| 2020-12 | 2020 | Need `prefixItems` for tuple validation; `unevaluatedProperties`; modern tooling |

**Default recommendation:** Draft 2020-12 for new specifications; Draft-07 for maximum compatibility.

---

## 3. SCHEMA ANATOMY

A complete JSON Schema contains these elements:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://vcadeveloper.com/schemas/json-prompt/architectural-spec/v1.0.0",
  "title": "Architectural Specification",
  "description": "JSON Schema for JSON PROMPT architectural specification documents",
  "type": "object",
  "properties": {
    "project_identity": {
      "$ref": "#/$defs/ProjectIdentity"
    },
    "site": {
      "$ref": "#/$defs/SiteSpecification"
    },
    "building": {
      "$ref": "#/$defs/BuildingSpecification"
    }
  },
  "required": ["project_identity", "site", "building"],
  "additionalProperties": false,
  "$defs": {
    "ProjectIdentity": {
      "type": "object",
      "properties": {
        "typology": {"type": "string"},
        "architectural_language": {"type": "string"},
        "design_phase": {
          "type": "string",
          "enum": ["concept", "schematic", "design_development", "construction_documentation"]
        }
      },
      "required": ["typology"],
      "additionalProperties": false
    }
  }
}
```

---

## 4. ESSENTIAL SCHEMA KEYWORDS

### Type Keywords

| Keyword | JSON Type | Example |
|---|---|---|
| `"type": "string"` | String | `"name": "Lyra"` |
| `"type": "number"` | Number (int or float) | `"height_m": 3.5` |
| `"type": "integer"` | Integer only | `"floor_count": 3` |
| `"type": "boolean"` | Boolean | `"has_pool": true` |
| `"type": "array"` | Array | `"rooms": [...]` |
| `"type": "object"` | Object | `"camera": {...}` |
| `"type": "null"` | Null | `"site_area_sqm": null` |
| `["string", "null"]` | String or null | Nullable string |

### Structural Keywords

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "area_sqm": { "type": "number" }
  },
  "required": ["name"],
  "additionalProperties": false,
  "minProperties": 1,
  "maxProperties": 20
}
```

### String Constraints

```json
{
  "type": "string",
  "minLength": 1,
  "maxLength": 200,
  "pattern": "^[A-Z]{2,4}-[0-9]{3}$",
  "enum": ["concept", "schematic", "design_development", "construction"]
}
```

### Number Constraints

```json
{
  "type": "number",
  "minimum": 0,
  "maximum": 100,
  "exclusiveMinimum": 0,
  "exclusiveMaximum": 100,
  "multipleOf": 0.5
}
```

### Array Constraints

```json
{
  "type": "array",
  "items": {
    "$ref": "#/$defs/RoomSpecification"
  },
  "minItems": 1,
  "maxItems": 50,
  "uniqueItems": true
}
```

---

## 5. COMPLEX TYPE DEFINITIONS

### oneOf — Exactly one of these schemas must match

```json
{
  "light_source": {
    "oneOf": [
      {
        "type": "object",
        "properties": {
          "type": {"const": "directional"},
          "direction": {"type": "string"},
          "color_temperature_k": {"type": "integer"}
        },
        "required": ["type", "direction"]
      },
      {
        "type": "object",
        "properties": {
          "type": {"const": "point"},
          "position": {"$ref": "#/$defs/Vector3"},
          "intensity": {"type": "number"}
        },
        "required": ["type", "position"]
      }
    ]
  }
}
```

### anyOf — At least one of these schemas must match

```json
{
  "material_reference": {
    "anyOf": [
      {"type": "string", "description": "Material name or code"},
      {"$ref": "#/$defs/MaterialSpecification"}
    ]
  }
}
```

### allOf — All schemas must match (composition / mixin pattern)

```json
{
  "luxury_room": {
    "allOf": [
      {"$ref": "#/$defs/BaseRoom"},
      {"$ref": "#/$defs/LuxuryFinishes"},
      {
        "properties": {
          "concierge_service": {"type": "boolean"}
        }
      }
    ]
  }
}
```

### not — Schema must NOT match

```json
{
  "material": {
    "type": "string",
    "not": {"enum": ["asbestos", "lead_paint"]}
  }
}
```

---

## 6. REUSABLE COMPONENT LIBRARY

### Common Reusable $defs

```json
{
  "$defs": {
    "Vector2": {
      "type": "object",
      "properties": {
        "x": {"type": "number"},
        "y": {"type": "number"}
      },
      "required": ["x", "y"]
    },
    "Vector3": {
      "type": "object",
      "properties": {
        "x": {"type": "number"},
        "y": {"type": "number"},
        "z": {"type": "number"}
      },
      "required": ["x", "y", "z"]
    },
    "ColorRGB": {
      "type": "object",
      "properties": {
        "r": {"type": "integer", "minimum": 0, "maximum": 255},
        "g": {"type": "integer", "minimum": 0, "maximum": 255},
        "b": {"type": "integer", "minimum": 0, "maximum": 255}
      },
      "required": ["r", "g", "b"]
    },
    "ColorHex": {
      "type": "string",
      "pattern": "^#[0-9A-Fa-f]{6}$"
    },
    "DimensionWithUnit": {
      "type": "object",
      "properties": {
        "value": {"type": "number"},
        "unit": {"type": "string", "enum": ["m", "cm", "mm", "ft", "in", "sqm", "sqft"]}
      },
      "required": ["value", "unit"]
    },
    "AssumedValue": {
      "type": "object",
      "properties": {
        "value": {},
        "status": {"const": "assumed"},
        "confidence": {"type": "string", "enum": ["high", "medium", "low"]},
        "override": {"type": "string"}
      },
      "required": ["value", "status"]
    },
    "PriorityLevel": {
      "type": "string",
      "enum": ["critical", "important", "desired", "nice_to_have", "avoid"]
    }
  }
}
```

---

## 7. SCHEMA DOCUMENTATION STANDARDS

Each schema property should include a `description` field that:
- Explains what the property represents
- States the expected value range or format
- Notes any domain-specific conventions
- Flags when the value affects other properties

```json
{
  "properties": {
    "ceiling_height_m": {
      "type": "number",
      "minimum": 2.1,
      "maximum": 15.0,
      "description": "Clear ceiling height in meters from finished floor to finished ceiling. Minimum 2.1m for habitable space (Australian NCC standard). Double-volume spaces typically 5.5–8.0m. Influences structural span and mechanical duct routing."
    }
  }
}
```

---

## 8. SCHEMA VERSIONING STRATEGY

### Semantic Versioning for Schemas

```
MAJOR.MINOR.PATCH

MAJOR: Breaking changes (removed required property, changed type)
MINOR: Backward-compatible additions (new optional property, expanded enum)
PATCH: Documentation fixes, description improvements
```

### Version declaration in schema

```json
{
  "$id": "https://vcadeveloper.com/schemas/json-prompt/architectural/v2.1.0",
  "_schema_version": {
    "version": "2.1.0",
    "changelog": {
      "2.1.0": "Added feng_shui_compliance optional object",
      "2.0.0": "Breaking: renamed 'area' to 'area_sqm' throughout",
      "1.0.0": "Initial schema"
    }
  }
}
```

---

## 9. SCHEMA VALIDATION TESTING PROTOCOL

After generating a schema, verify:

1. **Valid schema structure:** The schema itself is valid JSON
2. **Valid instance acceptance:** A known-good JSON instance validates against the schema
3. **Invalid instance rejection:** A known-bad JSON instance fails validation
4. **Required field enforcement:** Removing a required field causes validation failure
5. **Type enforcement:** Setting wrong types causes validation failure
6. **Range enforcement:** Out-of-range values cause validation failure

**Minimal test suite for every generated schema:**

```json
{
  "schema_tests": {
    "valid_instance": {/* minimal valid example */},
    "invalid_instance_missing_required": {/* missing required field */},
    "invalid_instance_wrong_type": {/* string where number required */},
    "invalid_instance_out_of_range": {/* value exceeding maximum */},
    "edge_case_minimum_valid": {/* only required fields */},
    "edge_case_full_valid": {/* all fields including optional */}
  }
}
```

---

## 10. GENERATING SCHEMA FROM JSON INSTANCE

When a user provides a JSON instance and asks for its schema:

**Step 1:** Analyze every key-value pair in the instance
**Step 2:** Identify types (`string`, `number`, `boolean`, `array`, `object`, `null`)
**Step 3:** Determine which keys should be `required`
**Step 4:** Identify value constraints (ranges, patterns, enums)
**Step 5:** Identify repeating structures for `$defs` extraction
**Step 6:** Generate schema that accepts the instance and reasonably rejects invalid variants

**Example — Generate schema from instance:**

Instance:
```json
{"name": "Lyra", "level": 15, "is_alive": true}
```

Generated schema:
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "name": {"type": "string", "minLength": 1},
    "level": {"type": "integer", "minimum": 1, "maximum": 100},
    "is_alive": {"type": "boolean"}
  },
  "required": ["name", "level", "is_alive"],
  "additionalProperties": false
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
