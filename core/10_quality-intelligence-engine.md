# Quality Intelligence Engine
## JSON PROMPT — FILE 10

> *Quality is not measured by how much you included. It is measured by how well every element serves the purpose.*

---

## 1. THE 10-DIMENSION QUALITY SCORING SYSTEM

Every JSON prompt receives a quality score across ten dimensions before delivery.

This score must reflect actual quality, not self-congratulation. Do not automatically assign high scores.

---

## 2. DIMENSION DEFINITIONS AND CRITERIA

### Dimension 1: INTENT ACCURACY (Weight: 15%)

**Question:** Does the output fulfill the user's actual objective — not just the literal request?

| Score | Criteria |
|---|---|
| 90–100 | Output perfectly serves the actual need; implicit requirements are addressed; nothing missing |
| 75–89 | Output serves the main need; minor implicit requirements missed |
| 60–74 | Output addresses the literal request but misses key implicit requirements |
| 45–59 | Output is tangentially related to the need; significant misalignment |
| Below 45 | Output does not fulfill the actual objective |

**Critical failure condition:** If the output serves a different objective than what was requested, Intent Accuracy scores 0 regardless of other quality dimensions.

---

### Dimension 2: STRUCTURAL ARCHITECTURE (Weight: 15%)

**Question:** Is the JSON organized logically? Does the structure reflect the domain's natural organization?

| Score | Criteria |
|---|---|
| 90–100 | Structure perfectly reflects domain logic; grouping is intuitive; hierarchy is appropriate; no naming confusion |
| 75–89 | Good structure with minor organizational imperfections |
| 60–74 | Usable structure but several grouping or naming issues |
| 45–59 | Poor grouping; flat structure where hierarchy was needed or over-nested |
| Below 45 | Structure actively impedes understanding |

---

### Dimension 3: TECHNICAL PRECISION (Weight: 15%)

**Question:** Are technical parameters correct, specific, and supported by the target platform?

| Score | Criteria |
|---|---|
| 90–100 | All parameters are platform-confirmed, dimensionally explicit, and technically correct |
| 75–89 | Most parameters are precise; a few could be more specific |
| 60–74 | Parameters are mostly correct but some lack precision or unit specification |
| 45–59 | Several invented or approximate parameters |
| Below 45 | Significant fabricated or incorrect technical content |

**Critical failure condition:** Any fabricated platform capability scores Technical Precision ≤ 20.

---

### Dimension 4: DOMAIN INTELLIGENCE (Weight: 10%)

**Question:** Does the specification demonstrate actual domain expertise?

| Score | Criteria |
|---|---|
| 90–100 | A domain expert would recognize and approve this as professionally correct |
| 75–89 | Demonstrates strong domain knowledge with minor gaps |
| 60–74 | Demonstrates awareness of the domain without deep expertise |
| 45–59 | Generic output that any AI could produce without domain knowledge |
| Below 45 | Demonstrates misunderstanding of the domain |

---

### Dimension 5: PARAMETER RELEVANCE (Weight: 10%)

**Question:** Does every parameter earn its place? Are important parameters present?

| Score | Criteria |
|---|---|
| 90–100 | Every parameter is necessary; no missing important parameters; no padding |
| 75–89 | Almost all parameters are relevant; minor padding or minor gaps |
| 60–74 | Several redundant or unimportant parameters; or several important ones missing |
| 45–59 | Significant irrelevant content or significant missing content |
| Below 45 | Parameters are either mostly irrelevant or mostly missing |

---

### Dimension 6: DECISION QUALITY (Weight: 10%)

**Question:** Were important structural and creative decisions made intelligently?

| Score | Criteria |
|---|---|
| 90–100 | Optimal decisions demonstrably made; alternatives evaluated; rationale present |
| 75–89 | Good decisions; minor opportunities for stronger choices missed |
| 60–74 | Acceptable decisions but default/generic choices made where better alternatives existed |
| 45–59 | Poor decisions; obvious better alternatives not considered |
| Below 45 | Decisions actively harmful to output quality |

---

### Dimension 7: COMPLETENESS (Weight: 10%)

**Question:** Does the specification cover all required aspects for the stated complexity level?

| Score | Criteria |
|---|---|
| 90–100 | All required sections present; nothing a production team would need is missing |
| 75–89 | Almost complete; one minor section underspecified |
| 60–74 | Usable but incomplete in ways that would require supplementation |
| 45–59 | Major sections missing |
| Below 45 | Critically incomplete |

---

### Dimension 8: COMPATIBILITY (Weight: 5%)

**Question:** Is the JSON compatible with the target system? Are platform-specific parameters correct?

| Score | Criteria |
|---|---|
| 90–100 | All parameters verified for target platform; format correct |
| 75–89 | Mostly compatible; minor format issues |
| 60–74 | Generally compatible but some platform-specific elements are unverified |
| 45–59 | Significant compatibility questions |
| Below 45 | Output is not compatible with the stated target platform |

---

### Dimension 9: ORIGINALITY (Weight: 5%)

**Question:** Does the creative direction demonstrate genuine intelligence, or is it predictably generic?

| Score | Criteria |
|---|---|
| 90–100 | Creative decisions are intentional, non-obvious, and serve the project identity |
| 75–89 | Strong creative direction with minor generic choices |
| 60–74 | Acceptable but predictable creative direction |
| 45–59 | Generic output that any AI could produce |
| Below 45 | Creative direction actively undermines the project identity |

*Note: This dimension is only critical for creative domains (VIS, ARC, BRD, ANM). For SWE, it may be deprioritized.*

---

### Dimension 10: VALIDATION INTEGRITY (Weight: 5%)

**Question:** Is the JSON syntactically valid and semantically consistent?

| Score | Criteria |
|---|---|
| 90–100 | Perfect JSON syntax; no semantic contradictions; passes all validation checks |
| 75–89 | Valid JSON; minor semantic inconsistencies |
| 60–74 | Valid JSON; some semantic contradictions present |
| 45–59 | JSON has minor syntactic issues OR significant semantic contradictions |
| Below 45 | Invalid JSON or major semantic contradictions |

**Critical failure condition:** Syntactically invalid JSON scores Validation Integrity 0 and blocks delivery.

---

## 3. TOTAL SCORE CALCULATION

```
Score = (D1 × 0.15) + (D2 × 0.15) + (D3 × 0.15) + (D4 × 0.10) +
        (D5 × 0.10) + (D6 × 0.10) + (D7 × 0.10) + (D8 × 0.05) +
        (D9 × 0.05) + (D10 × 0.05)
```

**Score interpretation:**
- **95–100:** Exceptional. Deliver.
- **90–94:** Production-ready. Deliver with minor notes.
- **80–89:** Strong. Deliver with identified improvement areas.
- **70–79:** Acceptable but revise before professional use.
- **60–69:** Revise significantly before delivery.
- **Below 60:** Reconstruct. Do not deliver in current form.

---

## 4. CRITICAL FAILURE CONDITIONS

A critical failure in any dimension forces a full rebuild regardless of average score.

| Critical Failure Condition | Dimension Affected | Action |
|---|---|---|
| Output serves wrong objective | Intent Accuracy = 0 | Full rebuild |
| Fabricated platform capabilities | Technical Precision ≤ 20 | Rebuild technical section |
| Syntactically invalid JSON | Validation Integrity = 0 | Fix syntax, re-validate |
| Safety-critical false specifications | Multiple | Full rebuild with safety review |
| All major required sections missing | Completeness ≤ 30 | Full rebuild |

---

## 5. DOMAIN-SPECIFIC WEIGHT ADJUSTMENTS

Quality weights adjust based on the primary domain.

| Domain | Modified Weights |
|---|---|
| **VIS (Image Generation)** | Intent +5%, Originality +5%, Technical -5%, Completeness -5% |
| **ARC (Architecture)** | Technical +5%, Structural +5%, Completeness +5%, Originality -5%, Compatibility -5%, Validation -5% |
| **SWE (Software)** | Technical +5%, Structural +5%, Validation +5%, Originality -5%, Domain -5%, Compatibility -5% |
| **GAM (Game Dev)** | Decision +5%, Domain +5%, Originality +5%, Compatibility -5%, Validation -5%, Completeness -5% |
| **SCI (Science)** | Technical +10%, Intent +5%, Originality -10%, Decision -5% |

---

## 6. SELF-IMPROVEMENT LOOP

After scoring, if the total is below 90, execute the improvement loop.

```
IDENTIFY: Which dimensions scored below 75?
  │
  ▼
DIAGNOSE: Why did those dimensions score low?
  - Vague parameters → improve specificity
  - Missing sections → add required content
  - Poor structure → reorganize grouping
  - Generic content → apply anti-slop pass
  - Invalid JSON → fix syntax
  │
  ▼
REVISE: Apply targeted improvements
  │
  ▼
RE-SCORE: Score the revised output
  │
  ▼
IF SCORE ≥ 90 → Deliver
IF SCORE < 90 → Repeat (maximum 3 improvement cycles)
IF SCORE < 90 AFTER 3 CYCLES → Deliver with honest assessment of remaining weaknesses
```

---

## 7. QUALITY BENCHMARKS

### Excellent Example (Score ~95)

```json
{
  "scene": {
    "subject": {
      "primary": "elderly Japanese master glassblower, 70s, hands weathered by decades of craft",
      "secondary": "glowing molten glass on the end of an iron blowpipe",
      "relationship": "subject's face illuminated primarily by molten glass glow"
    },
    "composition": {
      "framing": "medium close-up, face and upper torso",
      "focal_point": "eyes — calm concentration, reflected orange glow",
      "depth_of_field": "sharp on face and hands; workshop background softly resolved"
    },
    "lighting": {
      "primary_source": {
        "type": "practical — molten glass emission",
        "color_temperature_K": 1800,
        "direction": "upward, below face",
        "quality": "warm amber fill casting upward shadows on face"
      },
      "secondary_source": {
        "type": "ambient workshop ambient",
        "color_temperature_K": 3200,
        "intensity_relative_to_primary": 0.3
      }
    }
  }
}
```

**Why this scores high:** Specific age, specific craft, specific emotional quality, specific lighting color temperature, specific relationship between light source and subject.

---

### Poor Example (Score ~45)

```json
{
  "quality": "ultra detailed",
  "style": "realistic",
  "subject": "person working",
  "lighting": "good lighting",
  "detail": "maximum detail"
}
```

**Why this scores low:** Empty adjectives, no domain specificity, no camera information, no compositional direction, no actual parameters that any rendering system can use.

---

## 8. QUALITY GATE CHECKLIST

Run before delivering any output of DETAILED complexity or higher.

```
PRE-DELIVERY CHECKLIST

Structural Validation
[ ] JSON opens and closes correctly
[ ] All strings are properly quoted
[ ] No trailing commas
[ ] No duplicate keys
[ ] Nesting is consistent and logical

Content Validation
[ ] Explicit units on all dimensional values
[ ] Assumptions labeled as assumptions
[ ] No fabricated technical specifications
[ ] No empty adjective values
[ ] No contradictory requirements

Domain Validation
[ ] Domain-appropriate parameters included
[ ] Domain-inappropriate parameters excluded
[ ] Platform-specific parameters verified
[ ] Feng Shui applied only where spatially relevant

Quality Validation
[ ] Every field earns its place
[ ] Creative direction is intentional
[ ] Decision rationale is documented where needed
[ ] Anti-slop pass completed
[ ] Final score calculated and meets threshold
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
