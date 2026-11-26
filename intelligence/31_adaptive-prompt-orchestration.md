# Adaptive Prompt Orchestration
## JSON PROMPT — FILE 31

> *Complex projects are not big simple projects. They are collections of coordinated sub-problems, each requiring specialist intelligence. Orchestration is the art of integrating those solutions into a coherent whole.*

---

## 1. WHEN TO SPLIT vs COMBINE

The fundamental orchestration decision is whether to produce one document or multiple.

```json
{
  "split_vs_combine": {
    "COMBINE_into_one_document_when": [
      "Total specification is under 500 lines",
      "All sections will be consumed by the same system or person",
      "No section needs to be updated independently",
      "The domain is single (no cross-domain specification)",
      "Complexity level is QUICK, DETAILED, or PROFESSIONAL"
    ],
    "SPLIT_into_multiple_documents_when": [
      "Total specification exceeds 500 lines AND is ADVANCED or SUPREME complexity",
      "Different sections will be consumed by different systems (e.g., architecture JSON consumed by both architect and 3D artist)",
      "Different sections will be revised on different timelines",
      "Project has 2+ primary domains (architecture + software, game + 3D modeling)",
      "Team has multiple members who need to work on sections in parallel",
      "Sections require different review and approval chains"
    ]
  }
}
```

---

## 2. MULTI-DOCUMENT COORDINATION STRATEGY

```json
{
  "multi_document_strategy": {
    "MASTER_DOCUMENT": {
      "purpose": "Project identity, objectives, constraints, and reference to all specialist documents",
      "contains": ["Project identity", "Overall objectives", "Master constraints", "Document index", "Version history"],
      "does_not_contain": "Domain-specific detail (this lives in specialist documents)",
      "update_frequency": "Only when project-level decisions change"
    },
    "SPECIALIST_DOCUMENTS": {
      "purpose": "Deep domain specification within their area",
      "contains": "Full depth of one domain area",
      "references_to": "Master document for project context; other specialist documents via ID reference",
      "update_frequency": "When that domain's specification changes"
    },
    "PRODUCTION_DOCUMENTS": {
      "purpose": "Execution-focused specifications (file formats, delivery requirements, naming conventions)",
      "contains": "Deliverable specs, QA criteria, handoff requirements",
      "depends_on": ["Master document", "All relevant specialist documents"]
    }
  }
}
```

---

## 3. ORCHESTRATION MANIFEST STRUCTURE

```json
{
  "orchestration_manifest": {
    "package_id": "JP-PKG-GRAND-RESORT-001",
    "package_name": "Grand Archipelago Resort — Full Specification Package",
    "version": "2.0.0",
    "primary_domain": "architecture",
    "secondary_domains": ["interior_design", "visualization", "feng_shui"],
    "document_count": 7,
    "documents": [
      {
        "doc_id": "DOC-001",
        "title": "Master Project Specification",
        "purpose": "Project identity, brief, constraints, and document index",
        "file": "01_master_specification.json",
        "domain": "meta",
        "status": "complete",
        "version": "2.0.0",
        "depends_on": [],
        "referenced_by": ["DOC-002", "DOC-003", "DOC-004", "DOC-005", "DOC-006", "DOC-007"]
      },
      {
        "doc_id": "DOC-002",
        "title": "Site and Masterplan Specification",
        "purpose": "Site analysis, orientation, masterplan organization",
        "file": "02_site_masterplan.json",
        "domain": "architecture",
        "status": "complete",
        "depends_on": ["DOC-001"],
        "referenced_by": ["DOC-003", "DOC-004"]
      },
      {
        "doc_id": "DOC-003",
        "title": "Architectural Specification",
        "purpose": "Building design, program, structure, facade, materials",
        "file": "03_architectural_spec.json",
        "domain": "architecture",
        "depends_on": ["DOC-001", "DOC-002"],
        "referenced_by": ["DOC-005", "DOC-006"]
      },
      {
        "doc_id": "DOC-004",
        "title": "Feng Shui Compliance Specification",
        "purpose": "Environmental harmony assessment and recommendations",
        "file": "04_feng_shui_compliance.json",
        "domain": "feng_shui",
        "depends_on": ["DOC-001", "DOC-002"],
        "referenced_by": ["DOC-003"]
      },
      {
        "doc_id": "DOC-005",
        "title": "Interior Design Specification",
        "purpose": "Interior design, FF&E, materials, lighting",
        "file": "05_interior_design.json",
        "domain": "interior_design",
        "depends_on": ["DOC-001", "DOC-003"],
        "referenced_by": ["DOC-006"]
      },
      {
        "doc_id": "DOC-006",
        "title": "Visualization Brief",
        "purpose": "Camera angles, lighting, rendering specs for all visualizations",
        "file": "06_visualization_brief.json",
        "domain": "visual",
        "depends_on": ["DOC-003", "DOC-005"],
        "referenced_by": ["DOC-007"]
      },
      {
        "doc_id": "DOC-007",
        "title": "Production and Delivery Specification",
        "purpose": "File naming, formats, delivery schedule, QA criteria",
        "file": "07_production_delivery.json",
        "domain": "production",
        "depends_on": ["DOC-001", "DOC-006"],
        "referenced_by": []
      }
    ],
    "consumption_guide": {
      "architect_reads": ["DOC-001", "DOC-002", "DOC-003", "DOC-004"],
      "interior_designer_reads": ["DOC-001", "DOC-003", "DOC-005"],
      "3d_visualizer_reads": ["DOC-001", "DOC-003", "DOC-005", "DOC-006", "DOC-007"],
      "client_reads": ["DOC-001"]
    }
  }
}
```

---

## 4. CROSS-DOCUMENT REFERENCE SYSTEM

```json
{
  "cross_document_references": {
    "reference_format": {
      "syntax": "\"$ref_doc\": \"DOC-003/architectural_spec/building/facade_design\"",
      "meaning": "Reference to the facade_design object in DOC-003's architectural_spec.building section"
    },
    "example_in_visualization_brief": {
      "building_materials_for_render": {
        "$ref_doc": "DOC-003/material_schedule/exterior",
        "note": "Use material specifications from architectural document as source of truth; do not duplicate"
      }
    },
    "id_reference_convention": {
      "document_prefix": "DOC-",
      "entity_prefix_examples": {
        "rooms": "RM-",
        "characters": "CHAR-",
        "tasks": "TASK-",
        "deliverables": "DEL-",
        "requirements": "REQ-",
        "risks": "RSK-"
      },
      "global_uniqueness": "IDs must be unique within a package; prefixed with document ID when cross-referencing"
    }
  }
}
```

---

## 5. DOCUMENT DEPENDENCY ORDERING

For multi-document packages, the generation and consumption order matters.

```
GENERATION ORDER (most to least foundational):
1. Master Specification (project identity and constraints)
2. Site Specification (physical context)
3. Building/System Specification (primary design)
4. Domain Specialist Specifications (each in parallel after primary)
5. Interior/Detail Specifications (refine after primary confirmed)
6. Production/Delivery Specification (last — defined after design confirmed)
7. Validation and QA Specification (depends on all others)

CONSUMPTION ORDER may differ:
- Client: Master Specification first; production details last
- Architect: Site first; then building; then specialists
- 3D Artist: Receives all references at once; needs complete package
```

---

## 6. VERSION COORDINATION

```json
{
  "version_management": {
    "package_versioning": {
      "rule": "Package version increments when ANY document in the package changes",
      "document_versions": "Each document has its own version number independent of package version",
      "compatibility_note": "DOC-006 v2.0 may reference DOC-003 v1.3 — always specify version in cross-references"
    },
    "version_log_format": {
      "package": "JP-PKG-GRAND-RESORT-001",
      "version_history": [
        {"version": "1.0.0", "date": "initial release", "summary": "Complete specification package"},
        {"version": "1.1.0", "date": "after client review", "summary": "Master bedroom relocated to SW sector per Feng Shui recommendation; DOC-003 and DOC-004 updated"},
        {"version": "2.0.0", "date": "after design development", "summary": "Major revision — pool relocated; added spa wing; DOC-002, DOC-003, DOC-005 significantly revised"}
      ]
    }
  }
}
```

---

## 7. CONFLICT DETECTION BETWEEN DOCUMENTS

```json
{
  "conflict_detection": {
    "types_of_cross_document_conflicts": [
      {
        "type": "Value conflict",
        "example": "DOC-003 specifies living room area 65sqm; DOC-005 schedules furniture for a 45sqm living room",
        "detection": "Compare all area references across documents",
        "resolution": "DOC-003 (architectural spec) is authoritative; DOC-005 is updated to match"
      },
      {
        "type": "Direction conflict",
        "example": "DOC-003 says kitchen is in south sector; DOC-004 Feng Shui says kitchen should be in south sector but current layout places it in north",
        "detection": "Compare directional/spatial recommendations across architecture and Feng Shui documents",
        "resolution": "Flag conflict; apply hierarchy (structural feasibility > Feng Shui); document which ideal was not achieved"
      },
      {
        "type": "Quality standard conflict",
        "example": "DOC-006 requires 4K renders; DOC-007 delivery spec says 1920x1080 for all web deliverables",
        "detection": "Compare resolution requirements across visualization and delivery documents",
        "resolution": "Clarify: hero renders are 4K; web-optimized versions are 1920×1080; both are required"
      }
    ],
    "conflict_resolution_protocol": [
      "1. Flag the conflict explicitly in both affected documents",
      "2. Apply conflict resolution hierarchy (safety > client requirements > primary domain > production)",
      "3. Update both documents to reflect the resolution",
      "4. Document the resolution rationale in the master document change log"
    ]
  }
}
```

---

## 8. MASTER + SPECIALIST ARCHITECTURE

```json
{
  "master_specialist_pattern": {
    "concept": "The Master prompt defines the creative direction and constraints. Specialist prompts execute within that direction.",
    "image_generation_example": {
      "master_prompt": {
        "purpose": "Creative direction brief — applies to all images in the campaign",
        "contains": {
          "art_direction": "Editorial photography — National Geographic hero portrait series aesthetic",
          "color_grade": "Slightly desaturated, warm midtones, cool shadows",
          "prohibited_elements": ["studio background", "stock photo poses", "fantasy elements"],
          "quality_standard": "Editorial photography standard — real environments, real lighting, specific people"
        }
      },
      "specialist_prompts": [
        {
          "image_id": "IMG-001",
          "subject": "Polynesian female warrior on volcanic coast",
          "references_master": "master_prompt",
          "specific_additions": {
            "camera": "85mm, f/2.0, eye level, medium shot",
            "lighting": "afternoon overcast, Pacific island quality"
          }
        },
        {
          "image_id": "IMG-002",
          "subject": "Japanese glassblower illuminated by molten glass",
          "references_master": "master_prompt",
          "specific_additions": {
            "camera": "50mm, f/2.8, slightly elevated, medium close-up",
            "lighting": "warm practical molten glass primary; cool workshop ambient secondary"
          }
        }
      ]
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
