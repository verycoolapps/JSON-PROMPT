# Product and Industrial Design Intelligence
## JSON PROMPT — FILE 25

> *A product exists in the real world, in human hands, under real forces. A product JSON spec must reflect the physics, the ergonomics, the manufacturing reality, and the human experience of holding and using it.*

---

## 1. PRODUCT CONCEPT SPECIFICATION

```json
{
  "product_concept": {
    "product_name": "MERIDIAN — Premium Smart Water Bottle",
    "product_category": "Personal lifestyle product — hydration wearable",
    "design_brief_summary": "A thermal smart bottle that learns your hydration patterns, maintains optimal temperature for your preferred beverages, and communicates hydration status through subtle haptic and visual cues. Must feel premium enough to place on a boardroom table alongside a MacBook.",
    "primary_function": "Maintain beverage temperature (hot or cold) while tracking hydration intake",
    "secondary_functions": [
      "Bluetooth sync to iOS/Android health apps",
      "Hydration reminders via haptic pulse",
      "Temperature display on body-integrated LED ring",
      "Voice-to-app logging"
    ],
    "price_tier": "premium consumer — USD $89–$129 MSRP",
    "competitive_set": ["Hydro Flask ($50)", "YETI Rambler ($40)", "Ember Mug ($130)", "LARQ ($60)"],
    "differentiation": "Integration of temperature sensing AND hydration tracking in a form factor designed for professional context (desk and travel)"
  }
}
```

---

## 2. FUNCTIONAL REQUIREMENTS

```json
{
  "functional_requirements": [
    {"id": "FR-001", "priority": "critical", "requirement": "Maintain hot beverage at 60°C ±3°C for minimum 6 hours from initial pour at 90°C"},
    {"id": "FR-002", "priority": "critical", "requirement": "Maintain cold beverage at 5°C ±3°C for minimum 12 hours from initial fill at 2°C"},
    {"id": "FR-003", "priority": "critical", "requirement": "Track volume consumed with ±5% accuracy"},
    {"id": "FR-004", "priority": "critical", "requirement": "Display current beverage temperature on bottle body LED ring"},
    {"id": "FR-005", "priority": "critical", "requirement": "Bluetooth LE 5.1 connection to companion app"},
    {"id": "FR-006", "priority": "important", "requirement": "Haptic reminder every 30–60 minutes (user-configured interval)"},
    {"id": "FR-007", "priority": "important", "requirement": "Water resistance: IP68 — submersible to 1.5m for 30 minutes"},
    {"id": "FR-008", "priority": "important", "requirement": "Battery life: minimum 7 days between charges on typical usage"},
    {"id": "FR-009", "priority": "desired", "requirement": "Wireless charging (Qi)"},
    {"id": "FR-010", "priority": "desired", "requirement": "Voice command recognition for 'How much have I drunk today?'"}
  ]
}
```

---

## 3. ERGONOMICS AND ANTHROPOMETRICS

```json
{
  "ergonomics": {
    "target_hand_dimensions": {
      "grip_diameter_reference": "5th–95th percentile adult hand — requires testing on 20+ participants",
      "optimal_grip_diameter_mm": {"min": 60, "max": 75, "target": 68},
      "note": "Diameter > 75mm becomes difficult for smaller hands; < 60mm feels toy-like for larger hands"
    },
    "one_hand_operability": {
      "lid_operation": "Twist-and-pour lid operable with one hand — required; lever-lock is secondary",
      "grip_while_drinking": "No awkward wrist angle when drinking — opening angle < 15° from natural wrist position"
    },
    "weight_targets": {
      "empty_weight_g": {"target": 320, "maximum": 380, "note": "Above 380g feels heavy on desk; below 250g feels cheap"},
      "full_weight_g": {"calculated": "320 + 500 (water) = 820g maximum — comfortable for one-hand carry"}
    },
    "height_and_proportions": {
      "total_height_mm": 240,
      "diameter_at_base_mm": 70,
      "diameter_at_mid_body_mm": 68,
      "lid_height_mm": 45,
      "note": "Fits in standard car cup holder (diameter < 72mm at base)"
    },
    "carry_modes": {
      "modes": ["desk use", "bag carry (must fit 1L-slot bag pockets)", "gym bag", "daily commute"],
      "handle": "none — smooth profile; optional carrying loop on lid"
    },
    "surface_texture": {
      "primary_body": "matte powder coat over stainless steel — warm dry grip",
      "grip_zone_lower_third": "light laser-texture pattern — improves wet-hand grip",
      "lid": "smooth with single ridged gripping band"
    }
  }
}
```

---

## 4. MATERIAL AND MANUFACTURING

```json
{
  "materials": {
    "inner_vessel": {
      "material": "food-grade 18/8 stainless steel (304)",
      "wall_thickness_mm": 1.0,
      "surface_treatment": "electropolished interior — non-porous, odor-resistant",
      "note": "304 stainless is non-reactive with beverages; suitable for carbonated drinks"
    },
    "outer_shell": {
      "material": "food-grade 18/8 stainless steel (304)",
      "wall_thickness_mm": 0.8,
      "surface_treatment": {
        "primary": "powder coat — 60–80 micron thickness",
        "process": "electrostatic spray application",
        "curing_temperature_c": 200,
        "chip_resistance": "minimum 50kg/cm² cross-cut adhesion test"
      }
    },
    "vacuum_insulation": {
      "gap_mm": 8,
      "vacuum_level_pa": 0.01,
      "inner_liner_coating": "copper inner layer — reduces radiation heat transfer",
      "expected_thermal_performance": "< 2°C temperature change per hour at ambient 25°C"
    },
    "lid": {
      "material": "BPA-free Tritan copolyester",
      "sealing_element": "food-grade silicone gasket",
      "mechanism": "quarter-turn bayonet lock with audible click on engagement"
    },
    "electronics_housing": {
      "material": "ABS plastic with PC blend — impact-resistant",
      "mounting": "Adhesive bonded to outer shell at base",
      "sealing": "IP68-rated silicone seal at all penetrations"
    }
  },
  "manufacturing": {
    "primary_process": "deep-draw stainless steel forming for inner and outer vessels",
    "secondary_processes": ["CNC lathe turning for lid thread", "laser cutting for LED display aperture", "powder coat line"],
    "assembly": {
      "steps": [
        "Inner vessel electropolish and inspection",
        "Outer shell powder coat",
        "Electronics board assembly and test",
        "Vacuum evacuation (automated line)",
        "LED ring installation and sealing",
        "Lid assembly and sealing",
        "Final IP68 water pressure test",
        "Firmware flash and Bluetooth pairing test",
        "Final QC inspection",
        "Packaging"
      ]
    },
    "minimum_order_quantity": 500,
    "tooling_lead_time_weeks": 12,
    "unit_target_cogs_usd": 28
  }
}
```

---

## 5. TOLERANCES AND FIT

```json
{
  "tolerances": {
    "lid_thread": {
      "fit_class": "H7/g6 (clearance fit for smooth operation)",
      "tolerance_mm": "±0.1mm on thread diameter",
      "note": "Thread must engage with single smooth motion — no catching or cross-threading"
    },
    "vacuum_gap": {
      "target_mm": 8,
      "tolerance_mm": "±0.5mm",
      "critical_dimension": true,
      "note": "Gap < 7mm may allow heat bridging; gap > 9.5mm compromises outer shell diameter"
    },
    "led_ring_aperture": {
      "laser_cut_tolerance_mm": "±0.05mm",
      "note": "LED must be flush with or recessed 0.3mm below aperture surface"
    },
    "total_height_stack_up": {
      "components": ["base plate", "inner vessel", "vacuum gap", "outer shell", "lid engaged"],
      "total_nominal_mm": 240,
      "max_variation_mm": "±1.5mm"
    }
  }
}
```

---

## 6. ELECTRONICS SPECIFICATION

```json
{
  "electronics": {
    "microcontroller": "Nordic Semiconductor nRF52840 — Bluetooth 5.3 LE, low power",
    "sensors": {
      "volume_sensor": {
        "type": "load cell (4-point weighing)",
        "range_g": "0–600",
        "accuracy_g": "±5",
        "note": "Volume inferred from weight change using known liquid density"
      },
      "temperature_sensor": {
        "type": "NTC thermistor on inner vessel surface",
        "range_c": "-20 to +100",
        "accuracy_c": "±1"
      }
    },
    "display": {
      "type": "12-segment LED ring (APA102 or equivalent)",
      "diameter_mm": 55,
      "colors": ["red (hot ≥ 60°C)", "orange (warm 40–59°C)", "blue (cool 5–20°C)", "white (room temp)"],
      "brightness_levels": 8
    },
    "haptic": {
      "type": "Eccentric Rotating Mass (ERM) motor",
      "vibration_patterns": {
        "gentle_reminder": "3 pulses, 100ms each",
        "goal_achieved": "5 rapid pulses then 1 long",
        "connected": "2 pulses"
      }
    },
    "battery": {
      "type": "Li-Po 500mAh",
      "charging": "Qi wireless 5W",
      "charge_time_hours": 3,
      "runtime_days": {"estimated": 7, "usage_assumption": "1 Bluetooth sync per hour, 8 haptic reminders per day"}
    },
    "connectivity": {
      "bluetooth": "BLE 5.1 — connection range 10m typical",
      "protocol": "Custom GATT profile + Companion app",
      "compatibility": "iOS 14+, Android 8+"
    }
  }
}
```

---

## 7. SUSTAINABILITY

```json
{
  "sustainability": {
    "material_recyclability": {
      "stainless_steel": "100% recyclable — commonly recycled",
      "electronics": "Take-back program required; WEEE compliance for EU",
      "packaging": "FSC-certified paper; soy-based inks; no plastic bags or foam"
    },
    "longevity_design": {
      "target_product_lifespan_years": 10,
      "repair_philosophy": "Lid and electronics module user-replaceable — no proprietary tools required",
      "electronics_upgrade_path": "Electronics module designed for replacement when firmware no longer supported"
    },
    "carbon_footprint": {
      "manufacturing": "audit required — target offset program",
      "shipping": "sea freight preferred over air"
    }
  }
}
```

---

## 8. PRODUCT VISUALIZATION

```json
{
  "product_visualization": {
    "hero_render": {
      "view": "3/4 front perspective, slightly elevated",
      "background": "pure white (#FFFFFF) or light concrete texture",
      "lighting": "three-point studio setup: key light from camera-left, fill from camera-right, rim from behind",
      "surface_treatment": "matte powder coat on body; subtle reflection on lid chrome ring",
      "props": "white ceramic espresso cup alongside — establish scale and lifestyle context"
    },
    "lifestyle_renders": [
      {
        "scene": "Corporate desk with MacBook, notebook, and MERIDIAN",
        "purpose": "primary market — professional context"
      },
      {
        "scene": "Morning yoga mat, water visible inside near-transparent version",
        "purpose": "wellness lifestyle segment"
      }
    ],
    "exploded_view": {
      "components": ["lid", "gasket", "inner vessel", "vacuum space (illustrated)", "outer shell", "electronics module", "base"],
      "purpose": "technical documentation and marketing transparency"
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
