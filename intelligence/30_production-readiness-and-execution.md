# Production Readiness and Execution Intelligence
## JSON PROMPT — FILE 30

> *A specification that cannot be executed is not a specification — it is a wishlist. Production readiness means every requirement is testable, every deliverable is defined, and every dependency is mapped.*

---

## 1. PRODUCTION vs PROTOTYPE DISTINCTION

```json
{
  "production_stage_definitions": {
    "CONCEPT": {
      "characteristics": "Ideas, directions, rough intentions; not committed to specifics",
      "appropriate_precision": "Ranges, approximations, directional; mark all as conceptual",
      "deliverables": "Mood boards, sketches, written briefs"
    },
    "PROTOTYPE": {
      "characteristics": "Testing a specific approach; may be discarded; speed over completeness",
      "appropriate_precision": "Target values with acknowledgment that revision is expected",
      "deliverables": "Working prototype, proof of concept"
    },
    "PRODUCTION_DRAFT": {
      "characteristics": "Committed direction; will be refined but not reconceived; most values confirmed",
      "appropriate_precision": "Specific values; ranges only where genuinely flexible",
      "deliverables": "Complete specification with minor unknowns documented"
    },
    "FINAL_PRODUCTION": {
      "characteristics": "Will be built, deployed, or delivered; must be fully specified",
      "appropriate_precision": "No ranges; all values confirmed; all assumptions verified or explicitly flagged for pre-delivery resolution",
      "deliverables": "Production-ready specification; sign-off documentation"
    }
  }
}
```

---

## 2. DELIVERABLE SPECIFICATION STANDARDS

For every output claimed in a specification, define it completely.

```json
{
  "deliverable_specification_template": {
    "id": "DEL-001",
    "name": "Hero Product Render",
    "description": "Photorealistic 3D render of MERIDIAN water bottle from 3/4 front perspective",
    "file_format": "TIFF 16-bit or PNG 16-bit",
    "resolution_px": [3840, 2160],
    "color_space": "sRGB IEC61966-2.1",
    "dpi": 300,
    "background": "Pure white (#FFFFFF) with 10px soft shadow at base",
    "quantity": 1,
    "variations_required": ["Space Gray colorway", "Ocean Blue colorway"],
    "due_date": "TBD",
    "depends_on": ["DEL-002 (3D model completion)", "DEL-003 (texture finalization)"],
    "approval_required_from": "Creative Director",
    "storage_location": "Shared drive: /Project/MERIDIAN/Renders/Hero/",
    "naming_convention": "MERIDIAN_HeroRender_[Colorway]_v[version].png",
    "acceptance_criteria": [
      "No visible UV seams in final render",
      "Specular highlights consistent with lighting specification in Brief Section 4",
      "Color values within ±5 deltaE of approved color standard",
      "File delivered within 48 hours of model approval"
    ]
  }
}
```

---

## 3. FILE NAMING CONVENTIONS

```json
{
  "naming_conventions": {
    "general_principles": [
      "Date-prefix for documents that iterate over time: YYYYMMDD format",
      "Version suffix: _v1, _v2, _v3; approved versions: _APPROVED_v3",
      "No spaces in filenames — use underscores",
      "No special characters except underscores and hyphens",
      "Lowercase for digital assets; CamelCase for code and documentation files"
    ],
    "by_asset_type": {
      "renders": "[ProjectName]_[ViewName]_[Colorway]_[Stage]_v[version].[ext]",
      "3d_models": "[PREFIX]_[AssetName]_[Variant]_[LOD].[ext]",
      "textures": "T_[AssetName]_[MapType]_[Resolution].[ext]",
      "documents": "[YYYYMMDD]_[ProjectName]_[DocumentType]_v[version].pdf",
      "source_files": "[ProjectName]_[Software]_[Stage]_v[version].[ext]"
    },
    "examples": [
      "MERIDIAN_HeroRender_SpaceGray_Production_v3.png",
      "20241215_SOLARIS_BrandGuidelines_v2.1.pdf",
      "SK_Samurai_Hero_A_LOD0.fbx",
      "T_Samurai_Skin_BaseColor_4096.png"
    ]
  }
}
```

---

## 4. RESOLUTION AND FORMAT STANDARDS

```json
{
  "output_standards": {
    "print_production": {
      "minimum_resolution_dpi": 300,
      "preferred_format": "PDF/X-4 for print-ready; TIFF for image files",
      "color_space": "CMYK ISO Coated v2 for European print; SWOP for US",
      "bleed_mm": 3,
      "safe_area_mm": 5
    },
    "digital_screen": {
      "resolution_note": "Screen resolution is a function of pixel dimensions, not DPI (DPI only matters for print)",
      "formats": {
        "photography": "JPEG for web delivery (quality 85+); PNG for transparency; WebP for modern browsers",
        "graphics": "SVG for scalable; PNG for flat graphics",
        "video": "H.264 MP4 for compatibility; H.265/HEVC for efficiency; ProRes for archival"
      },
      "responsive_image_sizes": ["320px (mobile)", "768px (tablet)", "1440px (desktop)", "2880px (retina desktop)"]
    },
    "3d_rendering": {
      "presentation": "3840×2160 minimum (4K UHD)",
      "print_magazine": "4961×7016 at 300dpi (A3 size)",
      "social_media": {
        "instagram_square": "1080×1080",
        "instagram_portrait": "1080×1350",
        "instagram_story": "1080×1920",
        "linkedin_banner": "1584×396"
      }
    }
  }
}
```

---

## 5. DEPENDENCY CHAIN MAPPING

```json
{
  "dependency_mapping": {
    "example_architectural_visualization_project": {
      "tasks": [
        {
          "id": "TASK-01",
          "name": "Site survey and measurement",
          "depends_on": [],
          "blocks": ["TASK-02", "TASK-03"],
          "owner": "Licensed surveyor",
          "critical_path": true
        },
        {
          "id": "TASK-02",
          "name": "Architectural schematic design",
          "depends_on": ["TASK-01"],
          "blocks": ["TASK-04", "TASK-05"],
          "critical_path": true
        },
        {
          "id": "TASK-03",
          "name": "Soil/geotechnical investigation",
          "depends_on": ["TASK-01"],
          "blocks": ["TASK-06"],
          "critical_path": false
        },
        {
          "id": "TASK-04",
          "name": "3D model construction",
          "depends_on": ["TASK-02"],
          "blocks": ["TASK-07"],
          "critical_path": true
        },
        {
          "id": "TASK-05",
          "name": "Material specification",
          "depends_on": ["TASK-02"],
          "blocks": ["TASK-07"],
          "critical_path": false
        },
        {
          "id": "TASK-07",
          "name": "Photorealistic renders",
          "depends_on": ["TASK-04", "TASK-05"],
          "blocks": ["TASK-08"],
          "critical_path": true
        },
        {
          "id": "TASK-08",
          "name": "Client presentation",
          "depends_on": ["TASK-07"],
          "blocks": [],
          "critical_path": true
        }
      ],
      "critical_path_duration_weeks": 10,
      "parallel_work_opportunities": "TASK-03 runs in parallel with TASK-02 — no dependency"
    }
  }
}
```

---

## 6. QUALITY GATE CHECKLIST FOR DELIVERY

```json
{
  "pre_delivery_checklist": {
    "content_quality": {
      "every_deliverable_defined": "All deliverables have complete specification (format, resolution, naming, acceptance criteria)",
      "all_assumptions_flagged": "No silent assumptions — every assumed value documented and labeled",
      "contradictions_resolved": "No contradictory requirements in final specification",
      "domain_standards_met": "Output meets professional standards for primary domain"
    },
    "technical_quality": {
      "json_syntax_valid": "All JSON is syntactically valid — no trailing commas, unmatched brackets",
      "units_explicit": "All dimensional values have units in key name or value",
      "references_intact": "All ID references resolve to defined entities",
      "platform_params_verified": "Engine-specific parameters are confirmed for target platform"
    },
    "production_quality": {
      "naming_convention_applied": "All filenames and asset names follow stated convention",
      "version_numbers_correct": "Version numbers are sequential and logical",
      "dependencies_mapped": "All task dependencies are documented",
      "acceptance_criteria_testable": "Every acceptance criterion can be verified by an objective test"
    }
  }
}
```

---

## 7. ACCEPTANCE CRITERIA WRITING

Acceptance criteria must be SMART: Specific, Measurable, Achievable, Relevant, Testable.

```json
{
  "acceptance_criteria_quality": {
    "wrong_criteria": [
      "The image should look professional",
      "The app should be fast",
      "The model should have good topology",
      "The building should feel luxurious"
    ],
    "correct_criteria": [
      "The hero render must be 3840×2160px minimum; PNG or TIFF 16-bit; color profile sRGB; no visible UV seams",
      "API P95 response time must be < 200ms under 10,000 concurrent users (verified via K6 load test)",
      "Character mesh must have zero n-gons; zero isolated vertices; maximum pole valence 5; all joints meet specified edge loop counts",
      "Ceiling heights must be minimum 3.0m (measured FFL to FFC) throughout all living spaces; minimum 4.5m in double-volume lobby"
    ]
  }
}
```

---

## 8. RISK IDENTIFICATION AND MITIGATION

```json
{
  "risk_register": {
    "template": {
      "risk_id": "RSK-001",
      "description": "Site geotechnical conditions differ from assumptions",
      "probability": "medium",
      "impact": "high",
      "risk_score": "high",
      "mitigation": "Engage geotechnical engineer before structural design commitment",
      "contingency": "If poor soil conditions: redesign foundation; revise structural system; add budget contingency 15%",
      "owner": "Project Architect",
      "review_date": "Before schematic design completion"
    },
    "common_risks_by_domain": {
      "architecture": [
        "Site conditions differ from assumptions (high impact)",
        "Planning/zoning restrictions not identified early (medium impact)",
        "Material supply delays in specialized finishes (medium impact)"
      ],
      "software": [
        "Third-party API changes break integrations (medium impact)",
        "Database scaling bottleneck not identified until load testing (high impact)",
        "Security vulnerability discovered post-launch (high impact)"
      ],
      "3d_production": [
        "Asset poly count exceeds engine performance budget (medium impact)",
        "Texture resolution too large for target hardware memory (medium impact)",
        "Rig deformation issues not caught until animation production (high impact)"
      ]
    }
  }
}
```

---

## 9. PRODUCTION HANDOFF JSON STRUCTURE

```json
{
  "production_handoff": {
    "handoff_id": "HO-001",
    "from_phase": "Design Development",
    "to_phase": "Production / Implementation",
    "date": "[handoff date]",
    "document_package": {
      "specification_documents": ["master_spec_v3.0.json", "material_schedule_v2.1.json"],
      "reference_files": ["renders/hero_render_approved.tif", "client_brief_original.pdf"],
      "approval_records": ["client_approval_email_20241215.pdf"]
    },
    "outstanding_items": [
      {
        "item": "Site survey — exact dimensions not yet confirmed",
        "action_required": "Commission survey before detailed documentation begins",
        "responsible_party": "Project Manager",
        "deadline": "2 weeks from handoff"
      }
    ],
    "confirmed_items": [
      "Architectural language — Contemporary Tropical Modernism — approved",
      "Material palette — board-formed concrete, teak, dark steel — approved",
      "Feng Shui compliance requirements — documented in specification"
    ],
    "known_limitations": [
      "Structural system is conceptual — requires engineering review before documentation",
      "MEP specifications are preliminary — full coordination with engineers required"
    ],
    "next_milestone": "Schematic Design Review — 4 weeks from handoff"
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
