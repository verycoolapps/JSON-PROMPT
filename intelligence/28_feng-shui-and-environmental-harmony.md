# Feng Shui and Environmental Harmony Intelligence
## JSON PROMPT — FILE 28

> *Feng Shui is not superstition dressed in architecture. At its core, it is an ancient system for creating environments that support human wellbeing — through orientation, flow, balance, light, and the relationship between human beings and their natural context.*

---

## 1. WHEN TO ACTIVATE FENG SHUI INTELLIGENCE

Activate this module for:
- Residential architectural design
- Interior design projects
- Landscape design
- Spatial planning (office, retail, hospitality)
- Site orientation decisions
- Room positioning within buildings
- Water feature placement

Do NOT force Feng Shui into:
- Software architecture
- Game mechanics (unless the game is Feng Shui-themed)
- Product design (unless the product is a spatial product)
- Scientific research specifications
- Animation sequences

---

## 2. THE FUNDAMENTAL SCHOOLS

Three primary schools; state which is being applied.

```json
{
  "feng_shui_schools": {
    "CLASSICAL_FORM_SCHOOL": {
      "focus": "Physical environment — landform, water, mountains, vegetation",
      "tools": "Visual assessment of natural and built environment shapes",
      "application": "Site selection; building orientation relative to landforms",
      "strength": "Practical, observable; works without compass"
    },
    "CLASSICAL_COMPASS_SCHOOL": {
      "focus": "Compass direction; personal energy numbers; trigrams",
      "tools": "Luo Pan compass; Bagua; Kua number calculation",
      "application": "Entry orientation; bedroom position; desk direction",
      "strength": "Personal to individual; considers birth year"
    },
    "FLYING_STARS": {
      "focus": "Time-dimension; energy stars move in 20-year cycles",
      "tools": "Flying Star chart calculated from building facing direction and year built",
      "application": "Best room locations per decade; remedies for afflicted stars",
      "strength": "Most nuanced; accounts for time; most used by professional practitioners"
    },
    "BLACK_HAT_BTB": {
      "focus": "Simplified Western adaptation; Bagua aligned to entry door not compass",
      "tools": "Bagua overlay from main entry",
      "application": "Room designations relative to entry position",
      "note": "Differs significantly from Classical Compass — explicitly state which is used"
    }
  }
}
```

---

## 3. BAGUA MAP INTEGRATION

```json
{
  "bagua_integration": {
    "applied_school": "Classical Compass School",
    "orientation_reference": "True North compass bearing",
    "bagua_sectors": {
      "NORTH": {
        "life_area": "Career and Life Path",
        "element": "Water",
        "colors": ["Black", "Deep Navy", "Dark Blue"],
        "shapes": "Flowing, asymmetric, undulating",
        "materials": "Glass, water features, mirrors",
        "room_recommendations": "Home office (career sector); water feature; reflective surfaces",
        "avoid": "Fire elements (candles, red, triangular forms)"
      },
      "NORTH_EAST": {
        "life_area": "Knowledge and Self-Cultivation",
        "element": "Earth (Small Earth)",
        "colors": ["Sandy Yellow", "Terracotta", "Brown"],
        "shapes": "Square, low, stable",
        "materials": "Stone, ceramics, crystals",
        "room_recommendations": "Study; meditation room; library",
        "compass_range_degrees": "22.5–67.5"
      },
      "EAST": {
        "life_area": "Family and Health",
        "element": "Wood",
        "colors": ["Green", "Teal", "Light Blue"],
        "shapes": "Tall, columnar, vertical",
        "materials": "Wood, plants, bamboo",
        "room_recommendations": "Family living area; kitchen (nourishment); dining",
        "compass_range_degrees": "67.5–112.5"
      },
      "SOUTH_EAST": {
        "life_area": "Wealth and Abundance",
        "element": "Wood (Big Wood)",
        "colors": ["Purple", "Gold", "Green"],
        "materials": "Healthy plants; flowing water feature facing inward",
        "room_recommendations": "Home office; wealth-activating water feature",
        "compass_range_degrees": "112.5–157.5"
      },
      "SOUTH": {
        "life_area": "Fame and Reputation",
        "element": "Fire",
        "colors": ["Red", "Orange", "Bright Pink", "Purple"],
        "shapes": "Triangular, pointed, angular",
        "materials": "Candles, lights, awards, recognition symbols",
        "room_recommendations": "Living room (social reputation); kitchen (fire element home)",
        "compass_range_degrees": "157.5–202.5"
      },
      "SOUTH_WEST": {
        "life_area": "Love and Marriage",
        "element": "Earth (Big Earth)",
        "colors": ["Pink", "Red", "White"],
        "materials": "Pairs of objects; rose quartz; ceramic",
        "room_recommendations": "Master bedroom STRONGLY preferred in this sector",
        "compass_range_degrees": "202.5–247.5"
      },
      "WEST": {
        "life_area": "Children and Creativity",
        "element": "Metal",
        "colors": ["White", "Silver", "Gold", "Light Yellow"],
        "shapes": "Round, circular, domed",
        "materials": "Metal fixtures; circular shapes; white surfaces",
        "room_recommendations": "Children's bedrooms; creative studio; playroom",
        "compass_range_degrees": "247.5–292.5"
      },
      "NORTH_WEST": {
        "life_area": "Helpful People and Travel",
        "element": "Metal (Big Metal)",
        "colors": ["White", "Silver", "Gray"],
        "room_recommendations": "Study or home office; guest room",
        "compass_range_degrees": "292.5–337.5"
      },
      "CENTER": {
        "life_area": "Overall Health and Wellbeing",
        "element": "Earth",
        "colors": ["Yellow", "Earthy tones"],
        "materials": "Natural stone; ceramic tile",
        "design_note": "Center of home should be open if possible — a heavy structural element here can suppress health energy"
      }
    }
  }
}
```

---

## 4. QI FLOW PRINCIPLES

```json
{
  "qi_flow_design": {
    "fundamental_principles": {
      "qi_moves_like_water": "Qi flows in curves and meanders, not in straight lines. Avoid long straight corridors that allow Qi to rush through without pausing.",
      "sha_chi": "Straight lines pointing directly at main entry ('poison arrows') are harmful — from road alignment, corner of neighboring building, interior corridor",
      "si_chi": "Stagnant areas where Qi cannot circulate — dark corners, cluttered spaces, dead-end corridors"
    },
    "entry_design": {
      "approach": {
        "ideal": "Slightly curved path from gate/driveway to main door — allows Qi to gather gently",
        "avoid": "Direct straight path from street to door (Qi rushes in and out without circulating)"
      },
      "main_door": {
        "size": "Should be proportionate — neither too large (Qi disperses) nor too small (Qi restricted)",
        "direction": "Facing direction critically important; consult Bagua and Kua number",
        "threshold": "Slight step up from exterior (3–5cm) is beneficial — raises entry energy",
        "inside_view": "What one sees upon entering matters: pleasant artwork or plants are beneficial; direct view to toilet or kitchen is inauspicious"
      },
      "foyer_design": {
        "purpose": "Allow Qi to settle and distribute before moving through building",
        "features": ["Adequate space for Qi to pause (minimum 4–6m² foyer area)", "Natural light", "Pleasant first impression", "No clutter"],
        "critical_rule": "Cannot see straight through to rear of building from entry — prevents Qi rushing through"
      }
    },
    "corridor_design": {
      "length_principle": "Long straight corridors above 10m benefit from subtle curve or partitioned view break",
      "dead_end_resolution": "Dead-end corridors should have mirror at terminus to 'extend' Qi; or artwork to create focal point",
      "width_minimum_m": 1.2
    }
  }
}
```

---

## 5. FIVE ELEMENTS SYSTEM

```json
{
  "five_elements": {
    "cycle_types": {
      "generative_sheng": {
        "sequence": "Wood → Fire → Earth → Metal → Water → Wood",
        "application": "Place elements in generative sequence for activation and support"
      },
      "destructive_ke": {
        "sequence": "Wood → Earth → Water → Fire → Metal → Wood",
        "application": "Elements destroy in this sequence — avoid placing elements that destroy the sector's element"
      },
      "reductive": {
        "application": "Place the element that is generated by the overwhelming element to draw its energy"
      }
    },
    "element_manifestations": {
      "WOOD": {
        "materials": ["Timber", "Bamboo", "Natural fiber", "Paper", "Cork"],
        "shapes": ["Tall vertical", "Columnar", "Rectangular"],
        "colors": ["Green", "Teal", "Forest"],
        "living_elements": ["Plants", "Trees", "Fresh flowers"],
        "direction": "East and South-East"
      },
      "FIRE": {
        "materials": ["Candles", "Fireplaces", "Bright LED", "Red or orange objects"],
        "shapes": ["Triangular", "Pointed", "Angular", "Star-shaped"],
        "colors": ["Red", "Orange", "Bright Pink", "Purple", "Coral"],
        "direction": "South"
      },
      "EARTH": {
        "materials": ["Stone", "Ceramic", "Terracotta", "Crystals", "Marble", "Sandstone"],
        "shapes": ["Square", "Flat", "Low", "Horizontal"],
        "colors": ["Yellow", "Sandy", "Terracotta", "Beige", "Brown"],
        "direction": "Center, North-East, South-West"
      },
      "METAL": {
        "materials": ["Steel", "Aluminum", "Copper", "Gold", "Silver", "White stone"],
        "shapes": ["Round", "Oval", "Domed", "Circular"],
        "colors": ["White", "Silver", "Gold", "Light Gray"],
        "direction": "West, North-West"
      },
      "WATER": {
        "materials": ["Glass", "Mirrors", "Actual water", "Reflective surfaces", "Black stones"],
        "shapes": ["Flowing", "Asymmetric", "Undulating", "Irregular curves"],
        "colors": ["Black", "Deep Navy", "Dark Blue", "Charcoal"],
        "direction": "North"
      }
    }
  }
}
```

---

## 6. ROOM-BY-ROOM SPECIFICATIONS

```json
{
  "room_feng_shui_specifications": {
    "master_bedroom": {
      "preferred_sector": "South-West (love and stability) or South (activation) for primary occupant",
      "bed_position": {
        "best": "Diagonal from door — sees door without being directly in line with it; backed against solid wall",
        "avoid": ["Directly in line with door (sha chi from corridor)", "Under beam (structural pressure above head)", "Back against window (insufficient support)", "Head against toilet wall"]
      },
      "mirrors": "No mirrors directly facing bed — disturbing to sleep Qi; acceptable on wardrobe doors if doors kept closed at night",
      "electronics": "Minimize in bedroom; television especially problematic if facing bed directly",
      "colors": "Earth tones, skin tones, warm neutrals for South-West (relationship sector); avoid blue or black in love sector (Water over-balances Earth)"
    },
    "kitchen": {
      "placement": "South or East sectors ideal; avoid North sector (Water-Fire conflict with cooking)",
      "stove_position": "Command position — cook should be able to see entrance; if not possible, install mirror or reflective splashback",
      "stove_vs_sink": "Fire (stove) and Water (sink) should not be directly adjacent or facing; intervene with Earth element (wooden benchtop or stone tile) between",
      "clutter": "Critical — kitchen clutter blocks nourishment Qi; clear counters maintained"
    },
    "home_office": {
      "preferred_sector": "North (career), North-West (helpful people), or South-East (wealth)",
      "desk_position": "Command position — back to solid wall, diagonal view of door, cannot sit with back to window",
      "computer_orientation": "Screen should not reflect entrance door",
      "water_feature": "Small fountain or aquarium in North-East (knowledge) or South-East (wealth) of office interior"
    },
    "living_room": {
      "seating": "Sofas should not back to main window or entry door — solid wall behind primary seating preferred",
      "arrangement": "Create invitation for circular Qi movement — avoid all seating in one line",
      "focal_point": "Fireplace or TV wall as natural focal point; ensure it doesn't directly face entry"
    }
  }
}
```

---

## 7. WATER FEATURE PLACEMENT

```json
{
  "water_features": {
    "types": ["fountain", "water wall", "koi pond", "aquarium", "stream"],
    "beneficial_placement": {
      "exterior_south_east": "Wealth sector — most common recommendation for abundance activation",
      "exterior_north": "Career sector — water is North element (complementary)",
      "interior_north_or_south_east": "Office or entry foyer water feature"
    },
    "water_movement": {
      "direction": "Water should flow TOWARD the building, not away — flowing away symbolizes wealth leaving",
      "type": "Moving water preferred over static — static water can stagnate Qi",
      "maintenance": "Critical: stagnant or dirty water is worse than no water feature"
    },
    "size_proportionality": {
      "rule": "Water feature should be proportionate to building scale — overwhelming the entry is not beneficial",
      "small_apartment": "Desktop fountain or aquarium sufficient",
      "large_estate": "Pond or pool appropriate if properly positioned"
    },
    "placements_to_avoid": {
      "bedroom": "Water in bedroom disturbs sleep and can symbolize emotional turbulence",
      "directly_behind_main_door_interior": "Water rushing out symbolically before distribution",
      "south_sector": "Fire sector — Water-Fire conflict"
    }
  }
}
```

---

## 8. FENG SHUI vs STRUCTURAL FEASIBILITY

```json
{
  "hierarchy_of_priorities": {
    "RULE": "NEVER sacrifice structural safety, building code compliance, or fundamental spatial function for Feng Shui optimization.",
    "hierarchy": [
      {
        "priority": 1,
        "category": "Structural safety and engineering",
        "note": "Non-negotiable. No Feng Shui consideration overrides safety."
      },
      {
        "priority": 2,
        "category": "Building code and regulatory compliance",
        "note": "Legal requirement; non-negotiable."
      },
      {
        "priority": 3,
        "category": "Functional program requirements",
        "note": "The building must work spatially before it can be optimized for Feng Shui."
      },
      {
        "priority": 4,
        "category": "Feng Shui optimization",
        "note": "Applied within constraints of priorities 1–3; best available positioning given real-world constraints."
      }
    ],
    "conflict_resolution": "When ideal Feng Shui positioning conflicts with priorities 1–3, apply the best available Feng Shui solution within the constraints, and document which ideal positions could not be achieved and why. Remedies (cures) may partially compensate for non-ideal positions."
  }
}
```

---

## 9. FENG SHUI COMPLIANCE REPORT FORMAT

```json
{
  "feng_shui_compliance_report": {
    "project": "Tropical Villa — Grand Residence",
    "assessment_date": "[date]",
    "school_applied": "Classical Compass School with Flying Stars overlay",
    "building_facing_direction": "North-East — 45°",
    "sector_assessments": [
      {
        "sector": "South-West",
        "life_area": "Love and Relationship",
        "current_room": "Master Bedroom Suite",
        "compliance": "OPTIMAL — master bedroom in relationship sector",
        "recommendations": ["Earth tones in master palette", "No mirrors facing bed", "Pair of ceramic decorative objects"]
      },
      {
        "sector": "South",
        "life_area": "Fame and Reputation",
        "current_room": "Living Room",
        "compliance": "ACCEPTABLE — social space in fame sector activates public reputation",
        "recommendations": ["Fireplace or statement lighting activates Fire element", "Red or orange accent in this zone"]
      },
      {
        "sector": "North",
        "life_area": "Career",
        "current_room": "Home Office",
        "compliance": "OPTIMAL — career sector for work space",
        "recommendations": ["Dark tones acceptable (Water element)", "Small water feature appropriate", "Command desk position essential"]
      }
    ],
    "remedies_required": [
      {
        "issue": "Kitchen in West sector (Metal + Fire conflict)",
        "severity": "moderate",
        "remedy": "Earth-colored splashback between stove and sink zones; terracotta or stone mediation"
      }
    ],
    "disclaimer": "This assessment provides guidance based on traditional Feng Shui principles. Implementation should be calibrated with actual site conditions, personal Kua numbers of primary occupants, and professional Feng Shui consultation for comprehensive Flying Stars analysis."
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
