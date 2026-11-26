# Architecture and Spatial Design Intelligence
## JSON PROMPT — FILE 20

> *Architecture is not decoration of space. It is the deliberate organization of space to serve human life. A JSON prompt for architecture must reflect this — not just describe what it looks like, but specify how it works.*

---

## 1. ARCHITECTURAL SCALE INTELLIGENCE

Architecture operates at five distinct scales. Each scale has its own parameters and implications.

```
SCALE 1: URBAN / SITE
  - Site dimensions and boundaries
  - Relationship to street, neighbors, nature
  - Orientation and solar analysis
  - Access and circulation from public realm

SCALE 2: BUILDING
  - Building massing and footprint
  - Floor-to-floor heights and total building height
  - Structural system
  - Building envelope (facade, roof)

SCALE 3: FLOOR
  - Floor plate organization
  - Zone distribution (private / social / service)
  - Horizontal circulation (corridors, halls)
  - Emergency egress

SCALE 4: SPACE
  - Room dimensions and proportions
  - Ceiling heights
  - Natural light penetration
  - Ventilation and thermal performance
  - Door and window positions

SCALE 5: DETAIL
  - Material junctions
  - Surface finishes
  - Custom joinery
  - Hardware and fittings
```

---

## 2. SITE ANALYSIS JSON STRUCTURE

```json
{
  "site": {
    "identity": {
      "address": "assumed — tropical Southeast Asia context",
      "typology": "private residential",
      "legal_lot_dimensions": {
        "width_m": null,
        "depth_m": null,
        "total_area_sqm": {"value": 2000, "status": "assumed — verify with survey"}
      }
    },
    "orientation": {
      "true_north_bearing_degrees": {"value": 0, "status": "assumed — verify on site"},
      "street_frontage_direction": "north-east assumed — provides morning sun to social areas",
      "solar_analysis": {
        "equinox_solar_altitude_degrees": 70,
        "note": "Tropical latitude — high solar altitude; horizontal shading devices effective"
      },
      "prevailing_wind": {
        "direction": "south-west monsoon assumed",
        "implications": "Orient main outdoor living areas to receive prevailing breeze"
      }
    },
    "topography": {
      "character": "gently sloping — 3–5% grade from road to rear",
      "implications": "Split-level opportunity; natural drainage away from building"
    },
    "existing_vegetation": {
      "character": "assumed mature tropical trees on rear boundary",
      "design_implication": "Preserve for shade, privacy, and Feng Shui green element requirement"
    },
    "neighboring_context": {
      "north": "street frontage — public realm",
      "south": "rear garden — maximum privacy zone",
      "east": "neighboring residence — solid wall or planting screen required",
      "west": "open — potential afternoon sun management required"
    },
    "services_available": {
      "water": true,
      "electricity": true,
      "sewerage": "assumed — septic if not available",
      "telecommunications": true
    },
    "feng_shui_site_assessment": {
      "see_also": "intelligence/28_feng-shui-and-environmental-harmony.md",
      "primary_concerns": ["main entry orientation", "water feature placement", "rear support form"]
    }
  }
}
```

---

## 3. BUILDING PROGRAMMING (SPACE SCHEDULE)

```json
{
  "building_program": {
    "summary": {
      "typology": "luxury private residence",
      "total_gross_floor_area_sqm": {"value": 650, "status": "estimated — verify with brief"},
      "total_site_coverage_percent": {"value": 35, "note": "650m² gross / ~1850m² site footprint estimate"},
      "building_height_m": 7.5,
      "floors_above_grade": 2,
      "basement": false
    },
    "space_schedule": {
      "ground_floor": {
        "level_height_above_datum_m": 0.6,
        "clear_ceiling_height_m": 3.5,
        "total_area_sqm": 350,
        "spaces": [
          {"id": "GF-01", "name": "Entrance Foyer", "area_sqm": 25, "function": "arrival", "priority": "critical"},
          {"id": "GF-02", "name": "Living Room", "area_sqm": 65, "function": "social-primary", "priority": "critical"},
          {"id": "GF-03", "name": "Formal Dining", "area_sqm": 35, "function": "social-dining", "priority": "important"},
          {"id": "GF-04", "name": "Kitchen", "area_sqm": 30, "function": "service-food", "priority": "critical"},
          {"id": "GF-05", "name": "Scullery / Butler's Pantry", "area_sqm": 12, "function": "service-food-support", "priority": "important"},
          {"id": "GF-06", "name": "Informal Family Room", "area_sqm": 40, "function": "social-casual", "priority": "important"},
          {"id": "GF-07", "name": "Home Office / Library", "area_sqm": 25, "function": "work", "priority": "important"},
          {"id": "GF-08", "name": "Guest Bedroom with Ensuite", "area_sqm": 25, "function": "sleeping-guest", "priority": "desired"},
          {"id": "GF-09", "name": "Guest WC / Powder Room", "area_sqm": 5, "function": "bathroom-public", "priority": "critical"},
          {"id": "GF-10", "name": "Laundry / Utility", "area_sqm": 12, "function": "service-laundry", "priority": "critical"},
          {"id": "GF-11", "name": "Covered Outdoor Living", "area_sqm": 55, "function": "outdoor-living", "priority": "critical"},
          {"id": "GF-12", "name": "Pool Deck", "area_sqm": 80, "function": "outdoor-recreation", "priority": "important"},
          {"id": "GF-13", "name": "Swimming Pool", "area_sqm": 50, "function": "outdoor-amenity", "priority": "desired"}
        ]
      },
      "upper_floor": {
        "level_height_above_datum_m": 3.5,
        "clear_ceiling_height_m": 3.0,
        "total_area_sqm": 300,
        "spaces": [
          {"id": "UF-01", "name": "Master Bedroom Suite", "area_sqm": 55, "function": "sleeping-primary", "priority": "critical",
           "includes": ["sleeping area 35sqm", "walk-in wardrobe 10sqm", "ensuite 10sqm"]},
          {"id": "UF-02", "name": "Bedroom 2", "area_sqm": 25, "function": "sleeping-secondary", "priority": "critical"},
          {"id": "UF-03", "name": "Bedroom 3", "area_sqm": 20, "function": "sleeping-secondary", "priority": "critical"},
          {"id": "UF-04", "name": "Bedroom 4", "area_sqm": 18, "function": "sleeping-secondary", "priority": "important"},
          {"id": "UF-05", "name": "Bathroom 2 (shared)", "area_sqm": 10, "function": "bathroom", "priority": "critical"},
          {"id": "UF-06", "name": "Bathroom 3 (shared)", "area_sqm": 8, "function": "bathroom", "priority": "important"},
          {"id": "UF-07", "name": "Upper Lounge / Study Hub", "area_sqm": 25, "function": "secondary-living", "priority": "desired"},
          {"id": "UF-08", "name": "Master Terrace", "area_sqm": 30, "function": "outdoor-private", "priority": "important"},
          {"id": "UF-09", "name": "Void to Living Room", "area_sqm": 20, "function": "spatial-event", "priority": "important",
           "note": "Double volume connects ground and upper floor; creates spatial grandeur in living room"}
        ]
      }
    }
  }
}
```

---

## 4. STRUCTURAL SYSTEM

```json
{
  "structural_system": {
    "_disclaimer": "Conceptual specification only. All structural elements require engineering design and certification by a licensed structural engineer.",
    "primary_system": "reinforced concrete frame with flat plate slabs",
    "column_grid": {
      "primary_spacing_m": 7.5,
      "secondary_spacing_m": 6.0,
      "note": "7.5m primary spans allow column-free interior zones in living and dining areas"
    },
    "foundation": {
      "type": "assumed pad footings on firm soil — verify with geotechnical investigation",
      "depth_below_ground_m": {"value": 1.2, "status": "assumed — geotechnical investigation required"}
    },
    "floor_system": {
      "type": "post-tensioned concrete flat plate",
      "structural_depth_mm": 250,
      "note": "Flat plate eliminates downstand beams — maximizes ceiling height"
    },
    "roof_system": {
      "type": "low-pitch tropical roof — 5–10° slope for drainage",
      "material": "standing seam zinc / aluminum",
      "overhang_m": 1.5,
      "note": "Deep overhangs are critical in tropical climate — shade walls, reduce solar heat gain, protect openings from rain"
    },
    "walls": {
      "external": "200mm hollow concrete block with 50mm external insulation and render system",
      "internal_structural": "150mm hollow concrete block",
      "internal_non_structural": "90mm lightweight steel stud with plasterboard"
    }
  }
}
```

---

## 5. FACADE COMPOSITION

```json
{
  "facade_design": {
    "architectural_language": "contemporary tropical modernism",
    "primary_design_principles": [
      "Indoor-outdoor dissolution through framing and threshold design",
      "Material honesty — expressed concrete, natural timber, raw stone",
      "Horizontal datum lines creating visual calm",
      "Deep overhangs as the primary shading and weather protection device"
    ],
    "north_east_facade": {
      "street_frontage_treatment": "controlled opacity — private but not fortress-like",
      "primary_material": "board-formed concrete — 150mm ribbed horizontal pattern",
      "secondary_material": "natural timber battens as privacy screen over glazing",
      "glazing_ratio": "30% of facade area maximum for privacy and security on street side",
      "entry_expression": "recessed — slightly inset from facade plane, timber-framed void"
    },
    "south_west_facade_garden": {
      "strategy": "maximum openness to garden and pool",
      "primary_treatment": "fully retractable glazing system — pivot doors and sliding panels",
      "glazing_ratio": "70% of facade area",
      "shading": "1.5m horizontal concrete canopy continuous across entire garden facade",
      "pool_connection": "threshold-free — same level, same material, visual continuity"
    },
    "material_palette_summary": {
      "primary": "board-formed concrete — raw, honest, tropical-durable",
      "secondary": "natural teak timber — battens, frames, entry feature",
      "accent": "dark oxidized steel — canopy soffits, handrails, screen frames",
      "ground_plane": "large format stone — granite or basalt for pool and terrace area"
    }
  }
}
```

---

## 6. MATERIAL SPECIFICATIONS

```json
{
  "material_schedule": {
    "interior_ground_floor": {
      "living_dining": {
        "floor": "travertine marble, honed finish, large format 900×900mm",
        "walls": "white sand-textured plaster, minimal texture",
        "ceiling": "smooth white painted plaster",
        "accent_wall": "raw board-formed concrete feature wall — living room west wall"
      },
      "kitchen": {
        "floor": "large format porcelain tile 900×900mm — practical, durable",
        "benchtop": "Corian or Silestone — seamless, hygienic",
        "cabinetry": "lacquered MDF — satin white, handleless",
        "splashback": "back-painted glass or large format stone tile"
      },
      "corridors": {
        "floor": "continuous travertine from living areas — visual continuity",
        "ceiling": "smooth painted plaster"
      }
    },
    "interior_upper_floor": {
      "bedrooms": {
        "floor": "white oak engineered hardwood, 190mm plank, natural oil finish",
        "walls": "smooth painted plaster — warm white (NCS S 0502-Y)",
        "ceiling": "smooth painted plaster"
      },
      "master_ensuite": {
        "floor": "honed travertine 600×600mm",
        "walls_wet_zone": "large format marble tile, bookmatched calacatta",
        "freestanding_bath": "Carrara marble composite",
        "fixtures": "matte black fittings — Vola or equivalent"
      }
    },
    "exterior": {
      "pool_deck": "flamed granite non-slip, 600×300mm — charcoal",
      "terrace": "large format concrete pavers 1200×600mm — bush-hammered finish",
      "driveway": "exposed aggregate concrete",
      "garden_paths": "crushed granite gravel in steel edge restraint"
    }
  }
}
```

---

## 7. MEP COORDINATION

```json
{
  "mechanical_electrical_plumbing": {
    "_disclaimer": "Conceptual requirements. Full MEP design by licensed engineers required.",
    "hvac": {
      "system_type": "ducted split system with VRF (variable refrigerant flow)",
      "zoning": "5 zones minimum: ground-social, ground-service, master suite, upper-bedrooms, home office",
      "set_temperature_c": 24,
      "humidity_control": true,
      "note": "Passive cross-ventilation designed to reduce HVAC operating hours by minimum 40%"
    },
    "electrical": {
      "power_supply": "3-phase 415V assumed",
      "smart_home": "KNX or similar BMS for lighting, HVAC, security, AV integration",
      "solar_pv": "10kW minimum — roof orientation assessment required",
      "battery_storage": "15kWh minimum recommended"
    },
    "plumbing": {
      "hot_water": "solar-assisted heat pump — 400L minimum",
      "rainwater_harvesting": "10,000L tank minimum — garden irrigation",
      "pool_equipment": "variable speed pump, automatic pH/chlorine dosing, heat pump"
    },
    "fire_protection": {
      "note": "Local code compliance required. Residential sprinkler system recommended for luxury builds above 500sqm."
    }
  }
}
```

---

## 8. FENG SHUI INTEGRATION

```json
{
  "feng_shui_compliance": {
    "see_also": "intelligence/28_feng-shui-and-environmental-harmony.md for full protocol",
    "applied_school": "Classical Form School with Flying Stars overlay",
    "main_entry": {
      "direction": "north-east preferred — wealth and opportunity sector",
      "approach": "slightly curved entry path — slows Qi, allows observation of arrival",
      "threshold_treatment": "step up 150mm from drive level — raises energy of entry",
      "obstruction_check": "no direct axial view to rear garden from entry — prevents Qi rushing through"
    },
    "water_features": {
      "recommendation": "pool and water feature to south-east of entry when possible",
      "movement": "water feature near entry should have moving water — flowing wealth symbolism",
      "placement_constraint": "no large static water directly in front of main entry"
    },
    "master_bedroom": {
      "preferred_location": "south-west sector — relationship and stability zone",
      "bed_orientation": "head pointing north-west or south-west, away from door wall",
      "structural_constraints": "no overhead beam above bed position"
    },
    "kitchen_location": {
      "preferred_sector": "south — fire element compatibility",
      "constraints": "not directly opposite main entry; not on north wall (water-fire conflict)"
    },
    "structural_override": "Feng Shui positioning is advisory. Structural feasibility and building code take precedence where conflicts arise."
  }
}
```

---

## 9. VISUALIZATION SPECIFICATIONS

```json
{
  "visualization": {
    "required_views": [
      {
        "view_id": "VIZ-01",
        "name": "Street Approach — Day",
        "type": "eye-level perspective",
        "camera_position": "from street, 15m from building entry, 1.6m height",
        "time_of_day": "10am",
        "weather": "clear tropical morning",
        "purpose": "primary impression; marketing render"
      },
      {
        "view_id": "VIZ-02",
        "name": "Garden and Pool — Dusk",
        "type": "eye-level perspective from garden",
        "camera_position": "from pool far end, looking back at south-west facade",
        "time_of_day": "dusk — 6:30pm, sky still luminous",
        "weather": "clear, golden hour transitioning to civil twilight",
        "interior_lighting": "warm interior glow visible through glazing",
        "purpose": "lifestyle render; emotional centerpiece"
      },
      {
        "view_id": "VIZ-03",
        "name": "Living Room Interior — Day",
        "type": "interior perspective",
        "camera_position": "from glazed garden facade looking toward concrete feature wall",
        "time_of_day": "11am — sharp tropical sun activates deep overhangs",
        "purpose": "interior quality demonstration"
      },
      {
        "view_id": "VIZ-04",
        "name": "Master Suite Interior",
        "type": "interior perspective",
        "camera_position": "from room entrance, looking toward ocean-facing balcony",
        "time_of_day": "7am — morning light fills east-facing terrace",
        "purpose": "premium lifestyle communication"
      }
    ],
    "rendering_target": {
      "engine": "Lumion 2024, V-Ray for SketchUp, or Enscape — TBD based on modeling software",
      "resolution": "3840×2160 minimum for all final renders",
      "post_processing": "Lightroom or Photoshop — sky replacement if needed; color grade warm/calm"
    }
  }
}
```

---

## 10. WORKED EXAMPLE: LUXURY VILLA COMPACT JSON

A complete, production-usable JSON for a tropical luxury villa, optimized for PROFESSIONAL complexity level.

```json
{
  "_meta": {
    "document_type": "architectural_specification",
    "typology": "luxury private residence",
    "design_phase": "schematic_design",
    "version": "1.0.0",
    "status": "draft — not for construction; assumptions require verification"
  },
  "project": {
    "name": "Tropical Villa — Grand Residence",
    "client_brief_summary": "Contemporary tropical luxury home on suburban tropical site"
  },
  "site": {
    "area_sqm": {"value": 2000, "status": "assumed"},
    "orientation": "north-east street frontage (assumed)",
    "climate": "tropical humid (Köppen Af)"
  },
  "building": {
    "gross_floor_area_sqm": 650,
    "floors": 2,
    "height_m": 7.5,
    "structural_system": "RC frame, flat plate slabs",
    "architectural_language": "contemporary tropical modernism"
  },
  "program": {
    "bedrooms": 5,
    "bathrooms": 5,
    "living_areas": ["living room 65sqm", "dining 35sqm", "family room 40sqm"],
    "amenities": ["infinity pool 50sqm", "home office", "home cinema (optional)", "gym"]
  },
  "materials": {
    "primary_exterior": "board-formed concrete",
    "secondary_exterior": "natural teak timber",
    "primary_interior_floor": "travertine marble ground floor, white oak upper",
    "primary_interior_wall": "smooth painted plaster, warm white"
  },
  "feng_shui": {
    "entry_orientation": "north-east",
    "water_feature": "south-east of entry",
    "master_bedroom": "south-west sector preferred"
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
