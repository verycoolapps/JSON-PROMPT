# Interoperability and Compatibility
## JSON PROMPT — FILE 17

> *A technically perfect JSON prompt is worthless if the target system cannot parse it, does not support its parameters, or expects a different format.*

---

## 1. THE INTEROPERABILITY IMPERATIVE

Different systems consume JSON differently:
- Midjourney reads natural language prompts with `--parameter` flags, NOT structured JSON
- ComfyUI reads a node graph encoded as JSON, NOT a flat parameter list
- Unity reads component property JSON, NOT arbitrary key-value pairs
- A REST API expects JSON matching its defined schema, NOT creative interpretation

Understanding what format and parameters each target system actually accepts is as important as knowing what to specify.

---

## 2. TARGET ENGINE CAPABILITY MAPPING

### Image Generation Engines

| Engine | JSON Accepted? | Format Type | Key Consideration |
|---|---|---|---|
| Midjourney | No native JSON | Prompt string + flags | JSON must be TRANSLATED to MJ prompt text + flags |
| Stable Diffusion (A1111) | Yes, via API | Key-value parameters | Use exact parameter names from A1111 API |
| ComfyUI | Yes | Node graph JSON | Very different from key-value; node-based |
| DALL-E 3 (OpenAI API) | Yes | API request body | `prompt`, `size`, `quality`, `style` |
| Adobe Firefly | Yes, via API | API-specific schema | Reference Adobe developer docs |
| Flux (BFL API) | Yes, via API | `prompt`, model variant, steps, guidance | BFL-specific API format |

**Critical rule for Midjourney:** When generating for Midjourney, produce the actual formatted prompt text PLUS a metadata JSON. Do not pretend Midjourney accepts raw JSON parameter objects.

Correct Midjourney output format:
```json
{
  "midjourney_prompt": "elderly wizard, candlelit stone library, editorial portrait, 85mm lens, golden hour backlight, dramatic shadows --ar 2:3 --v 6.1 --style raw --quality 2",
  "_prompt_components": {
    "subject": "elderly wizard",
    "setting": "candlelit stone library",
    "style": "editorial portrait",
    "technical": "85mm lens, golden hour backlight, dramatic shadows",
    "flags": {"ar": "2:3", "v": "6.1", "style": "raw", "quality": "2"}
  }
}
```

---

## 3. UNIVERSAL vs ENGINE-SPECIFIC PARAMETER SEPARATION

Design JSON prompts with two clearly separated sections:

**Universal Creative Parameters:** These describe WHAT to create. Any system can interpret these (or a human can translate them).

**Engine-Specific Parameters:** These tell a specific system HOW to create it. Only valid for the named engine.

```json
{
  "creative_specification": {
    "_note": "Universal — interpretable by any AI image generator or human artist",
    "subject": "samurai warrior in full armor, standing in rain",
    "composition": "low angle looking up at subject, wide establishing shot",
    "lighting": "harsh directional rain-diffused backlight, rim lighting on armor edges",
    "atmosphere": "heavy rain, steam from hot armor plates, volumetric mist",
    "color_palette": "desaturated — steel grays, dark indigo, gold accent only on crest",
    "style_reference": "Kurosawa cinematography, Seven Samurai"
  },
  "engine_specific": {
    "stable_diffusion_xl": {
      "_note": "Engine-specific — only valid for SDXL",
      "prompt": "samurai warrior full armor rain, low angle cinematic, rim lighting, heavy rain atmosphere, steam, Kurosawa film style, desaturated, steel gray indigo gold",
      "negative_prompt": "cartoon, anime, colorful, bright, happy, modern clothing",
      "steps": 35,
      "cfg_scale": 8,
      "sampler_name": "DPM++ 2M Karras",
      "width": 896,
      "height": 1152
    },
    "midjourney_v6": {
      "_note": "Engine-specific — translate creative spec to MJ syntax",
      "prompt": "samurai warrior full armor standing in heavy rain, low angle looking up, rim lighting on armor, Kurosawa Seven Samurai cinematography, desaturated steel gray indigo, volumetric mist --ar 7:9 --v 6.1 --style raw --quality 2"
    }
  }
}
```

---

## 4. API VERSIONING AWARENESS

API parameters change between versions. JSON PROMPT must acknowledge version dependencies.

```json
{
  "_api_version_note": {
    "midjourney": "Parameters specified for v6.1. --style parameter behaves differently in v5.x. --personalization not available in this spec.",
    "stable_diffusion": "Parameters specified for A1111 v1.9.x API. ComfyUI workflow structure differs completely.",
    "openai_dalle": "Specified for DALL-E 3 (gpt-4 vision model, 2024). DALL-E 2 uses different size options."
  }
}
```

---

## 5. CROSS-PLATFORM JSON DESIGN PRINCIPLES

When the target platform is UNKNOWN, design JSON that:

1. Separates creative intent from technical execution
2. Uses universal descriptive language for creative parameters
3. Marks engine-specific sections as `[ENGINE-VERIFY]`
4. Provides clear creative intent that any capable system can interpret

```json
{
  "creative_intent": {
    "summary": "Platform-agnostic creative specification",
    "can_be_translated_to": ["Midjourney prompt", "Stable Diffusion prompt", "DALL-E text", "artist brief"]
  }
}
```

---

## 6. FORMAT ADAPTATION RULES

Different platforms expect different naming conventions and formats.

| Platform | Key Convention | Example |
|---|---|---|
| REST APIs (generic) | `snake_case` | `max_tokens`, `temperature` |
| JavaScript / JSON (web) | `camelCase` or `snake_case` (mixed) | `maxTokens` or `max_tokens` |
| Unity C# properties | `PascalCase` | `MaxDistance`, `EmissionColor` |
| Python dictionaries | `snake_case` | `learning_rate`, `batch_size` |
| AWS CloudFormation | `PascalCase` | `InstanceType`, `MaxSize` |
| Docker Compose | `snake_case` | `image`, `container_name` |
| Kubernetes YAML (not JSON but adjacent) | `camelCase` | `containerPort`, `imagePullPolicy` |

**Rule:** Always match the target platform's key convention. Explicitly document which convention was used.

---

## 7. ENCODING CONSIDERATIONS

### UTF-8 (Always)

JSON is always UTF-8. When generating JSON that contains non-ASCII characters (accented letters, ideographic characters, symbols):

Option A: Use the actual Unicode character
```json
{"name": "Résumé", "greeting": "こんにちは"}
```

Option B: Use Unicode escape sequences (maximum compatibility)
```json
{"name": "Résumé", "greeting": "こんにちは"}
```

**Recommendation:** Use actual Unicode characters in human-readable JSON. Use escape sequences in systems where encoding might be uncertain.

### Special Character Escaping Requirements

| Character | Escaped form | Use case |
|---|---|---|
| `"` | `\"` | Quotes within strings |
| `\` | `\\` | Literal backslash |
| `/` | `\/` or `/` | Either is valid; `\/` is safe in HTML contexts |
| Newline | `\n` | Line break within string value |
| Tab | `\t` | Tab character within string |
| Carriage return | `\r` | Rarely needed |

---

## 8. NULL HANDLING ACROSS PLATFORMS

Different systems treat JSON `null` differently.

| System | null behavior | Recommendation |
|---|---|---|
| Most REST APIs | Null means "clear this field" | Use null for intentional clearing |
| Some SDKs | Null triggers validation error | Use absent key instead of null |
| SQL databases | Maps to NULL | Safe to use |
| GraphQL | Explicit null distinction | Distinguish null vs missing |
| Midjourney | Does not accept JSON | N/A |
| Stable Diffusion API | Null not recommended | Omit field rather than null |

**Rule:** Prefer **absent key** over `null` when a field is simply not applicable. Reserve `null` for explicitly clearing a previously set value or for fields where the system expects the key to always be present.

---

## 9. BACKWARD COMPATIBILITY STRATEGIES

When updating an existing JSON structure, preserve backward compatibility:

### Strategy 1: Additive changes only
Add new optional fields; never remove or rename existing required fields.

### Strategy 2: Version field
Include a version field so consumers know which schema version to validate against.

### Strategy 3: Deprecation markers
Mark deprecated fields before removing them.

```json
{
  "material": {
    "color": "#ffffff",
    "legacy_color_name": {
      "_deprecated": true,
      "_deprecated_in_version": "2.0.0",
      "_replaced_by": "material.color (use hex code)",
      "value": "white"
    }
  }
}
```

---

## 10. KNOWN INCOMPATIBILITIES AND WORKAROUNDS

| Incompatibility | Description | Workaround |
|---|---|---|
| MJ doesn't accept JSON | Midjourney only takes text prompts + flags | Generate MJ-formatted prompt string; include JSON as metadata |
| ComfyUI workflow ≠ simple JSON | ComfyUI encodes node graph, not parameters | Provide node configuration JSON, not generic parameter JSON |
| SD A1111 vs ComfyUI | Same model, completely different JSON format | Label clearly which format is being provided |
| GLTF vs FBX naming | Bone naming conventions differ | Specify target format in naming convention section |
| Unity vs Unreal coordinates | Different handedness and up-axis | Declare coordinate system; apply transform if needed |
| iOS vs Android UI | Different gesture patterns, screen dimensions | Separate platform specifications |
| PostgreSQL vs MongoDB | Relational vs document schema | Different data model design; not cross-compatible |

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
