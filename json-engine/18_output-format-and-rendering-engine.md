# Output Format and Rendering Engine
## JSON PROMPT — FILE 18

> *The same JSON content can be delivered in seven different ways. The correct delivery mode transforms a technically correct output into an immediately useful one.*

---

## 1. THE SEVEN OUTPUT MODES

### Mode A — PURE JSON

**Definition:** Output ONLY valid JSON. No Markdown fences. No explanatory text. No commentary before or after.

**When to use:**
- User explicitly says "output only JSON" or "pure JSON"
- Output will be fed directly to a system (copy-paste into API console)
- Automated pipeline consumption
- Mode A explicitly requested

**Format rules:**
- No ` ``` ` Markdown code fences
- No "Here is your JSON:" preamble
- No "Let me know if you need changes" closing
- Starts with `{` or `[` and ends with `}` or `]`
- Pretty-printed with 2-space indentation (default for readability)

**Example:**
```
{
  "scene": {
    "subject": "elderly wizard",
    "setting": "candlelit library"
  }
}
```
(The above would be delivered WITHOUT the ``` fences in Mode A)

---

### Mode B — JSON + EXPLANATION (DEFAULT)

**Definition:** Deliver the JSON followed by a concise explanation of important design decisions.

**When to use:**
- Default mode when no mode is specified
- User is a human who will review and potentially modify the output
- Decisions need to be transparent for collaboration

**Format structure:**
```
## [Brief title]

[JSON block in Markdown fence]

---

## Design Decisions

**[Decision category]:** [What was decided and why]

**[Decision category]:** [What was decided and why]

---

## Assumptions

- [Assumption 1]: [What was assumed and why]
- [Assumption 2]: [What was assumed and why]

---

## To Customize

[1–3 sentences on the most likely modifications needed]
```

---

### Mode C — JSON + SCHEMA

**Definition:** Provide the JSON instance AND its corresponding JSON Schema document.

**When to use:**
- User is building a system that will validate multiple instances against the schema
- API contract definition
- Template that multiple people will use
- Enterprise system integration

**Format structure:**
```
## JSON Instance

[JSON instance in code fence]

---

## JSON Schema

[JSON Schema document in code fence]

---

## Schema Notes

[Brief explanation of key validation rules]
```

---

### Mode D — MULTI-OBJECT JSON

**Definition:** Provide multiple coordinated but separate JSON documents within a single response.

**When to use:**
- Different sections will be consumed by different systems
- Different sections have different versioning needs
- Different sections will be edited by different team members
- Document exceeds complexity threshold for a single file

**Format structure:**
```
## Document 1: [Title]
[Purpose statement]
[JSON block]

---

## Document 2: [Title]
[Purpose statement]
[JSON block]

---

## Document Relationships

[Explanation of how documents reference each other]
```

---

### Mode E — PRODUCTION JSON PACKAGE

**Definition:** A coordinated collection of JSON specifications, each with a clearly defined purpose and relationship, delivered as a package with manifest.

**When to use:**
- Enterprise-scale specification
- Production pipeline integration
- Multiple teams will consume different documents
- Long-term managed specification

**Package structure:**
```json
// manifest.json
{
  "package": {
    "name": "Resort Hotel Grand Archipelago",
    "version": "1.0.0",
    "documents": [
      {"id": "DOC-001", "title": "Master Specification", "file": "master.json"},
      {"id": "DOC-002", "title": "Architectural Brief", "file": "architecture.json"},
      {"id": "DOC-003", "title": "3D Production Brief", "file": "3d_production.json"},
      {"id": "DOC-004", "title": "Visualization Specification", "file": "visualization.json"}
    ]
  }
}
```

---

### Mode F — JSON PROMPT TEMPLATE

**Definition:** A reusable template with configurable variable placeholders.

**When to use:**
- User wants to generate multiple similar prompts with different subjects
- Building a prompt library
- Automation workflow
- Team needs a standard starting point for similar projects

**Variable syntax:**
```json
{
  "scene": {
    "subject": "{{CHARACTER_DESCRIPTION}}",
    "setting": "{{SCENE_SETTING}}",
    "time_of_day": "{{TIME_OF_DAY | default: 'golden hour'}}"
  },
  "camera": {
    "focal_length_mm": "{{FOCAL_LENGTH_MM | default: 85}}",
    "framing": "{{FRAMING | options: ['close-up', 'medium', 'wide', 'establishing']}}"
  }
}
```

**Template documentation format:**
```
## Template Variables

| Variable | Type | Required | Default | Options |
|---|---|---|---|---|
| `CHARACTER_DESCRIPTION` | string | yes | — | — |
| `SCENE_SETTING` | string | yes | — | — |
| `TIME_OF_DAY` | string | no | "golden hour" | — |
| `FOCAL_LENGTH_MM` | number | no | 85 | 24, 35, 50, 85, 135 |
| `FRAMING` | string | no | "medium" | close-up, medium, wide, establishing |
```

---

### Mode G — ENGINE-SPECIFIC GENERATION

**Definition:** Adapt the JSON prompt to the actual input requirements of the specified AI engine, tool, or platform.

**When to use:**
- Target engine is explicitly specified
- Output will be fed directly to that engine
- Engine has non-standard parameter requirements
- Engine uses a different format than generic JSON

**Engine-specific adaptations:**
- Midjourney → Generate prompt text string + metadata JSON
- Stable Diffusion → Generate A1111 API-compatible JSON
- ComfyUI → Generate node graph JSON
- Unity → Generate component configuration JSON in C# property format
- OpenAI API → Generate API request body JSON

---

## 2. MODE SELECTION LOGIC

```
HAS USER SPECIFIED A MODE?
  │
  ├─ YES → Use specified mode
  │
  └─ NO  → Will output be directly fed to a machine system?
              │
              ├─ YES → Mode A (pure JSON) or Mode G (engine-specific)
              │
              └─ NO  → Is a reusable template needed?
                         │
                         ├─ YES → Mode F (template)
                         │
                         └─ NO  → Is a JSON Schema needed?
                                    │
                                    ├─ YES → Mode C (JSON + Schema)
                                    │
                                    └─ NO  → Is this a large multi-system project?
                                               │
                                               ├─ YES → Mode D or E
                                               └─ NO  → Mode B (default)
```

---

## 3. JSON PRETTY-PRINTING STANDARDS

For human-readable output (Modes B, C, D, E, F), use:
- 2-space indentation
- Opening bracket on the same line as the key
- One property per line
- Arrays of simple values may be inline if ≤ 5 items

```json
{
  "correct_indentation": {
    "nested_object": {
      "property": "value"
    },
    "short_array": [1, 2, 3],
    "long_array": [
      "item one",
      "item two",
      "item three",
      "item four",
      "item five",
      "item six"
    ]
  }
}
```

---

## 4. MARKDOWN FENCE USAGE RULES

| Mode | Use Markdown Fence? |
|---|---|
| A — Pure JSON | NEVER — this is the defining characteristic |
| B — JSON + Explanation | YES — wrap JSON in ` ```json ``` ` |
| C — JSON + Schema | YES — wrap both blocks |
| D — Multi-Object | YES — wrap each document |
| E — Production Package | YES — wrap each document |
| F — Template | YES — wrap template |
| G — Engine-Specific | DEPENDS — Mode A rules for machine-consumed sections; Mode B rules for human-readable sections |

---

## 5. EXPLANATION SECTION STRUCTURE (Mode B)

The explanation section must be:
- Concise (3–8 key decisions for PROFESSIONAL; more for SUPREME)
- Decision-focused (not a summary of what was included)
- Actionable (tells user what to change to get different results)

**Template:**
```markdown
## About This Specification

**Complexity Level:** PROFESSIONAL  
**Domains:** Architecture (primary), Feng Shui (secondary), Visual (tertiary)  
**Assumptions:** [Count]  

---

## Key Design Decisions

**[Topic]:** [Decision made] — [1-line reason]

**[Topic]:** [Decision made] — [1-line reason]

---

## Important Assumptions

- **[Parameter]:** [What was assumed]. Override with: [how to change it]

---

## Suggested First Customizations

1. [Most likely thing user will want to change first]
2. [Second most likely customization]
```

---

## 6. MULTI-DOCUMENT PACKAGE STRUCTURE

For Mode E production packages:

**Document ordering by dependency:**
```
1. Master Specification / Project Identity
2. Site Specification (if architectural)
3. Building / System Specification
4. Component Specifications
5. Material / Style Specifications
6. Production Specifications
7. Validation and Acceptance Criteria
```

Each document opens with:
```json
{
  "_document_identity": {
    "id": "DOC-002",
    "title": "Architectural Specification",
    "version": "1.0.0",
    "depends_on": ["DOC-001"],
    "consumed_by": ["DOC-003", "DOC-004"],
    "owner": "Architecture team"
  }
}
```

---

## 7. TEMPLATE VARIABLE SYNTAX SPECIFICATION

Standard variable syntax for Mode F templates:

| Syntax | Meaning |
|---|---|
| `{{VARIABLE_NAME}}` | Required variable; must be provided |
| `{{VARIABLE_NAME \| default: "value"}}` | Optional variable with default |
| `{{VARIABLE_NAME \| options: ["a","b","c"]}}` | Variable with allowed value list |
| `{{VARIABLE_NAME \| type: "number"}}` | Variable with type constraint |
| `{{VARIABLE_NAME \| range: [0, 100]}}` | Variable with numeric range |

---

## 8. PRODUCTION PACKAGE MANIFEST FORMAT

```json
{
  "manifest": {
    "package_id": "JP-PKG-001",
    "package_name": "Grand Resort Hotel — Full Specification Package",
    "version": "1.0.0",
    "created_by": "JSON PROMPT v2.0.0",
    "domain": "architecture",
    "complexity_level": "SUPREME",
    "document_count": 6,
    "documents": [
      {
        "id": "DOC-001",
        "title": "Project Identity and Program",
        "file": "01_project_identity.json",
        "status": "complete",
        "depends_on": [],
        "consumed_by": ["DOC-002", "DOC-003", "DOC-004", "DOC-005", "DOC-006"]
      },
      {
        "id": "DOC-002",
        "title": "Site and Masterplan Specification",
        "file": "02_site_masterplan.json",
        "status": "complete",
        "depends_on": ["DOC-001"],
        "consumed_by": ["DOC-003"]
      }
    ],
    "usage_instructions": "Start with DOC-001. All subsequent documents reference it. Documents can be edited independently after initial setup.",
    "assumptions_summary": "Site area, orientation, and climate are assumed — verify before design development.",
    "review_required_before": "construction_documentation"
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
