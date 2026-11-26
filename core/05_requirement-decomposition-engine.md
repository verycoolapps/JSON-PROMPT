# Requirement Decomposition Engine
## JSON PROMPT — FILE 05

> *A brief is a compressed description of a complex need. Requirement decomposition is the discipline of fully expanding that compression before writing a single JSON key.*

---

## 1. THE DECOMPOSITION IMPERATIVE

Users compress their needs into brief language because that is how humans communicate. JSON prompts must decompress those needs into fully specified, organized, executable requirements.

**Brief:** "Design me a luxury spa resort"

**Compressed meaning contains:**
- Building typology (resort hotel with spa facilities)
- Site requirements (access, landscaping, privacy)
- Program elements (reception, treatment rooms, pools, restaurants, accommodations)
- Spatial relationships (public to private hierarchy)
- Dimension standards (treatment room minimum 20m², pool deck proportions)
- Material philosophy (natural, durable, luxurious, maintenance-low)
- Climate response (shading, ventilation, humidity management)
- Lighting strategy (circadian-supporting wellness lighting)
- Brand positioning (what tier of luxury? ultra-luxury, premium, lifestyle?)
- Target guest (couple wellness retreat? corporate burnout recovery? medical spa?)
- Feng Shui compliance (flow, water features, orientation)
- Visualization requirements (drone aerial, interior atmosphere, water reflections)

That single brief contains approximately 80 decomposed requirements.

---

## 2. REQUIREMENT TAXONOMY

Every decomposed requirement must be classified into one of four types.

### Type 1: FUNCTIONAL REQUIREMENTS

What the system/output must DO.

Functional requirements define behavior and capability.

Examples:
- "The hotel must accommodate 120 guest rooms"
- "The API must respond in < 200ms at P95"
- "The character must have 48 bones for facial rigging"
- "The 3D render must include day and night variants"

**JSON representation:**
```json
{
  "functional_requirements": [
    {
      "id": "FR-001",
      "requirement": "Hotel accommodates minimum 120 guest rooms",
      "priority": "critical",
      "testable": true,
      "test_criterion": "Room count verification on floor plans"
    }
  ]
}
```

### Type 2: NON-FUNCTIONAL REQUIREMENTS

What quality characteristics the output must possess.

Non-functional requirements define HOW WELL the system performs its functions.

Examples:
- "The application must handle 10,000 concurrent users"
- "The 3D model must render in under 30 seconds in Blender on a 4090"
- "The brand identity must remain legible at sizes down to 16px"
- "The architectural design must achieve passive cooling to below 32°C"

**JSON representation:**
```json
{
  "non_functional_requirements": [
    {
      "id": "NFR-001",
      "category": "performance",
      "requirement": "API response time < 200ms at P95 under 10,000 concurrent users",
      "priority": "critical",
      "measurement_method": "Load testing with K6 or Locust"
    }
  ]
}
```

### Type 3: CONSTRAINT REQUIREMENTS

What the output MUST NOT do or CANNOT include.

Constraints are hard boundaries. They cannot be traded off.

Examples:
- "Must not use proprietary file formats — GLTF only"
- "Must not exceed $500,000 construction budget"
- "Must not include religious imagery"
- "Must be compatible with iOS 14 and above"
- "Cannot use the color red — existing brand prohibits it"

**JSON representation:**
```json
{
  "constraints": [
    {
      "id": "CON-001",
      "type": "technical",
      "constraint": "Export format must be GLTF 2.0 only",
      "rationale": "Target platform (web browser WebGL) requires GLTF",
      "negotiable": false
    }
  ]
}
```

### Type 4: ASSUMPTION REQUIREMENTS

What JSON PROMPT has assumed where the user did not specify.

Assumptions must be explicit, documented, and reversible.

Examples:
- "Assumed site area: 2,000m² based on 'large residential property'"
- "Assumed target renderer: Stable Diffusion XL — no platform specified"
- "Assumed building orientation: north-facing entry based on Feng Shui default"
- "Assumed budget tier: mid-range professional tool (not enterprise)"

**JSON representation:**
```json
{
  "assumptions": [
    {
      "id": "ASM-001",
      "assumption": "Site area estimated at 2,000m² for a large tropical villa",
      "confidence": "medium",
      "impact_if_wrong": "High — affects floor plate size, unit count, landscaping budget",
      "override_instruction": "Replace site_area_sqm with verified survey data"
    }
  ]
}
```

---

## 3. PRIORITY SCORING

Assign priority scores to every decomposed requirement.

| Priority | Label | Description | Action if conflicting |
|---|---|---|---|
| P1 | CRITICAL | Cannot be absent without failure | Preserve at all costs |
| P2 | IMPORTANT | Significantly improves outcome | Preserve unless P1 conflict |
| P3 | DESIRED | Enhances quality | Sacrifice if needed |
| P4 | NICE-TO-HAVE | Optional enhancement | Include if free |
| AVOID | PROHIBITION | Must not be included | Never include |

---

## 4. THE DECOMPOSITION WATERFALL

For complex requests (PROFESSIONAL complexity and above), execute this full decomposition sequence.

```
LEVEL 1: BRIEF
  User's words, compressed
  │
  ▼
LEVEL 2: OBJECTIVES
  What is the user trying to achieve?
  (3–7 clear objective statements)
  │
  ▼
LEVEL 3: REQUIREMENTS
  What must exist for objectives to be met?
  (Functional, Non-functional, Constraints)
  │
  ▼
LEVEL 4: PARAMETERS
  What specific values configure each requirement?
  (Dimensions, quantities, settings, options)
  │
  ▼
LEVEL 5: DEPENDENCIES
  Which requirements depend on which others?
  (Structural relationships between requirements)
  │
  ▼
LEVEL 6: CONSTRAINTS
  What cannot be changed?
  (Hard limits, prohibitions, fixed parameters)
  │
  ▼
LEVEL 7: DELIVERABLES
  What exactly will be produced and in what format?
  (Output specification)
```

---

## 5. WORKED EXAMPLE: "Build me a luxury mansion"

This example demonstrates full decomposition of a 4-word brief.

### Input Brief
"Build me a luxury mansion"

### Level 1: Brief
"Build me a luxury mansion" — 5 words containing approximately 80 requirements

### Level 2: Objectives

```
OBJ-001: Create a comprehensive architectural JSON specification for a luxury private residence
OBJ-002: Enable high-quality architectural visualization of the design
OBJ-003: Provide spatial programming sufficient for interior design coordination
OBJ-004: Establish material and finish specifications for construction documentation
OBJ-005: Integrate site, climate, and Feng Shui parameters for holistic design intelligence
```

### Level 3: Requirements (extracted from "luxury mansion")

**Functional Requirements:**
```
FR-001 [P1] Building must function as a single-family private residence
FR-002 [P1] Minimum 4 bedrooms (luxury typically implies 4+)
FR-003 [P1] Minimum 3 bathrooms plus master ensuite
FR-004 [P2] Dedicated home office space
FR-005 [P2] Entertainment and social areas separated from private family areas
FR-006 [P2] Staff quarters (assumption — verify with user)
FR-007 [P2] Garage for minimum 2 vehicles
FR-008 [P3] Swimming pool as amenity (luxury residential expectation)
FR-009 [P3] Outdoor living areas integrated with interior
FR-010 [P3] Home cinema or entertainment room
FR-011 [P3] Gym or wellness room
FR-012 [P4] Wine cellar
FR-013 [P4] Smart home automation systems
```

**Non-Functional Requirements:**
```
NFR-001 [P1] Quality tier: ultra-premium finishes throughout
NFR-002 [P1] Structural design must be buildable (no conceptual impossibilities)
NFR-003 [P2] Minimum ceiling height: 3.0m throughout living areas; 4.0m in double-volume spaces
NFR-004 [P2] Natural light penetration to all primary living spaces
NFR-005 [P2] Cross-ventilation possible in tropical variant (or HVAC fully specified)
NFR-006 [P2] Privacy from adjacent properties and street
NFR-007 [P3] Durable materials appropriate to climate
NFR-008 [P3] Maintenance-conscious material selection
```

**Constraint Requirements:**
```
CON-001 [CRITICAL] Cannot specify structural engineering calculations as engineered — mark as conceptual
CON-002 [CRITICAL] Feng Shui parameters must not override structural safety requirements
CON-003 [P1] Site dimensions unknown — all area calculations are proportionally estimated
```

**Assumption Requirements:**
```
ASM-001 Site area: 1,500–3,000m² (typical luxury residential plot)
ASM-002 Climate: Tropical (default to Bali/Singapore-style tropical modern unless stated)
ASM-003 Style: Contemporary tropical modernism (default "luxury" in absence of specified style)
ASM-004 Budget tier: Ultra-high-end residential (AUD $3M+, USD $2M+)
ASM-005 Building area target: 500–900m² gross floor area
ASM-006 Floors: 2 stories above grade, possible basement
ASM-007 Orientation: North-facing main entry assumed for Feng Shui and solar optimization
```

### Level 4: Parameters (sample extraction)

```json
{
  "building_parameters": {
    "typology": "luxury private residence",
    "site_area_sqm": {"estimated": 2000, "range": [1500, 3000], "status": "assumption"},
    "gross_floor_area_sqm": {"estimated": 650, "range": [500, 900], "status": "assumption"},
    "floors_above_grade": 2,
    "basement": "optional — recommend for wine cellar and home cinema",
    "ceiling_heights": {
      "ground_floor_living_m": 3.5,
      "upper_floor_bedrooms_m": 3.0,
      "double_volume_lobby_m": 7.0
    },
    "bedroom_count": 5,
    "bathroom_count": 6,
    "garage_capacity_vehicles": 3
  }
}
```

### Level 5: Dependencies

```
FR-008 (pool) DEPENDS ON adequate site area → triggers ASM-001 importance
NFR-003 (ceiling height) AFFECTS structural span → influences structural system choice
FR-009 (outdoor living) DEPENDS ON FR-008 (pool area) and site area → cascading
FR-010 (home cinema) MAY CONFLICT WITH NFR-005 (ventilation) if placed below grade
```

### Level 6: Constraints Summary

```
1. No structural engineering calculations as engineered facts
2. No fabricated site dimensions
3. Feng Shui parameters are advisory, not overriding
4. All assumptions clearly labeled
```

### Level 7: Deliverables

```
1. Complete architectural JSON specification
2. Mode B output (JSON + explanation)
3. PROFESSIONAL complexity level
4. Feng Shui integration where spatially relevant
5. Visualization parameters for rendering
```

This decomposition produces a 50+ requirement architecture from a 5-word brief, ensuring the generated JSON has genuine depth and utility.

---

## 6. DEPENDENCY MAPPING

Requirements have dependencies that must be mapped before JSON generation.

### Dependency Types

**Sequential dependency:** B cannot be specified without A.
- Example: Room sizes cannot be specified without site dimensions being estimated first.

**Conditional dependency:** B only exists if A is true.
- Example: Underground parking only exists if site allows basement construction.

**Conflict dependency:** A and B cannot both be true simultaneously.
- Example: "Open plan" and "maximum acoustic separation between rooms" are in direct conflict.

**Amplifying dependency:** A makes B more valuable.
- Example: Specifying a dramatic double-volume lobby makes the chandelier specification more important.

### Mapping Format

```json
{
  "dependency_map": [
    {
      "requirement_id": "FR-008",
      "depends_on": "ASM-001",
      "dependency_type": "conditional",
      "condition": "Pool requires minimum site area of 1,000m²"
    },
    {
      "requirement_a": "FR-005",
      "requirement_b": "NFR-004",
      "dependency_type": "amplifying",
      "note": "Natural light requirement strengthens the need for spatial separation between private and social zones"
    }
  ]
}
```

---

## 7. REQUIREMENT CONFLICT DETECTION

Before generating JSON, scan all decomposed requirements for conflicts.

### Common Conflict Patterns

| Pattern | Example | Resolution |
|---|---|---|
| Performance vs Quality | "Real-time AND maximum quality" | Provide two variants or tier the quality |
| Scale vs Intimacy | "500 guests AND intimate atmosphere" | Zone-based design with intimate sub-spaces |
| Budget vs Specification | "Ultra-luxury AND low cost" | Prioritize key luxury elements, simplify supporting areas |
| Minimal vs Detailed | "Minimalist design AND highly ornate details" | Choose one as primary; treat other as accent |
| Privacy vs Transparency | "Full glass walls AND maximum privacy" | Smart glass, orientation control, or screening |

---

## 8. REQUIREMENT OUTPUT FORMAT

For ADVANCED and SUPREME complexity levels, output a structured requirements section before the main JSON.

```json
{
  "_requirements_summary": {
    "total_requirements": 24,
    "critical": 7,
    "important": 10,
    "desired": 5,
    "nice_to_have": 2,
    "prohibitions": 3,
    "assumptions": 8,
    "unresolved_conflicts": 1,
    "conflict_note": "Pool size conflicts with implied site area — resolved by assuming 2,000m² site"
  }
}
```

This summary helps users understand the scope of decomposition that was performed.

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
