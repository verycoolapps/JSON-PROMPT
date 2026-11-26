# 3D Modeling and Digital Asset Intelligence
## JSON PROMPT — FILE 21

> *A 3D model is not a sculpture — it is a production asset with technical requirements that determine how it can be animated, textured, rendered, and deployed. Every technical decision in modeling has downstream consequences.*

---

## 1. ASSET CLASSIFICATION

Before specifying any 3D asset, classify it:

| Classification | Description | Key Implications |
|---|---|---|
| **Game-ready** | For real-time rendering in game engines | Polygon budget critical; LOD required; baked textures |
| **Cinematic** | For film/animation production rendering | No polygon limit; subdivision surface; procedural materials |
| **Visualization** | For architectural or product renders | Moderate poly; PBR materials; camera-specific detail |
| **XR/Web** | For VR, AR, or WebGL deployment | Aggressive optimization; GLTF 2.0 target; small textures |
| **Print/Fabrication** | For 3D printing or CNC | Watertight mesh; no internal geometry; manifold topology |

---

## 2. GEOMETRY SPECIFICATION

```json
{
  "geometry": {
    "asset_name": "samurai_warrior_hero",
    "classification": "game-ready",
    "target_engine": "Unreal Engine 5",
    "polygon_budget": {
      "lod0_tris": 50000,
      "note": "Hero character — higher budget justified; standard NPC would be 15,000–25,000",
      "budget_distribution": {
        "head_and_face": "12,000 tris (24%) — facial animation priority",
        "torso_and_armor": "18,000 tris (36%) — visible hero detail",
        "arms_and_hands": "8,000 tris (16%) — animation deformation zones",
        "legs_and_feet": "7,000 tris (14%)",
        "accessories": "5,000 tris (10%) — sword, scabbard, cloth elements"
      }
    },
    "lod_hierarchy": [
      {"level": 0, "distance_m": "0–10", "tris": 50000},
      {"level": 1, "distance_m": "10–25", "tris": 20000},
      {"level": 2, "distance_m": "25–60", "tris": 8000},
      {"level": 3, "distance_m": "60+", "tris": 2000}
    ],
    "mesh_type": "triangulated — no quads in export; quads maintained in modeling software for topology integrity",
    "pivot_point": "world origin (0,0,0) at character foot level, centered X/Y",
    "scale": "real-world scale — 1 unit = 1 meter; character height 1.75m"
  }
}
```

---

## 3. TOPOLOGY REQUIREMENTS

Good topology enables clean deformation, efficient texturing, and future modification. Topology is not just aesthetic — it is structural.

```json
{
  "topology_requirements": {
    "primary_rule": "quads only in modeling — no triangles or n-gons in source file; triangulate only on export",
    "edge_flow_requirements": [
      {
        "region": "facial_topology",
        "requirement": "concentric loops around eyes and mouth; radiating loops from nose base",
        "reason": "Facial animation requires smooth deformation around expression muscles"
      },
      {
        "region": "elbow_joint",
        "requirement": "3–4 edge loops for each joint; loops perpendicular to bone axis",
        "reason": "Prevents pinching and webbing during extreme bend poses (135°+ flexion)"
      },
      {
        "region": "shoulder_joint",
        "requirement": "5–6 edge loops; gradient from denser to sparser away from joint center",
        "reason": "Shoulder has 3 axes of rotation; most complex joint topology in humanoid"
      },
      {
        "region": "knee_joint",
        "requirement": "3 edge loops minimum; consider popliteal geometry for high-resolution",
        "reason": "Knee deformation especially visible in running/crouching animations"
      }
    ],
    "pole_management": {
      "maximum_valence": 5,
      "minimum_valence": 3,
      "placement_rule": "place poles in low-deformation areas only (forehead, shin, back of torso)"
    },
    "ngons": "zero tolerance — all faces must be quads in source file",
    "isolated_vertices": "none — all vertices must be connected to at least one edge"
  }
}
```

---

## 4. UV MAPPING SPECIFICATION

```json
{
  "uv_mapping": {
    "uv_channels": [
      {
        "channel": 0,
        "purpose": "primary texture mapping",
        "packing_strategy": "UDIM tiles — 1001 (head/face), 1002 (torso), 1003 (legs), 1004 (arms/hands)",
        "note": "UDIM enables different texture resolutions per body region"
      },
      {
        "channel": 1,
        "purpose": "lightmap UV (Unreal Engine 5 Lumen fallback)",
        "packing_strategy": "single 0–1 UV space, no overlap, padding: 4 texels at 4096",
        "note": "Lightmap UVs must have zero overlapping islands"
      }
    ],
    "texel_density": {
      "head_and_face": {"density": 2048, "unit": "texels_per_meter", "note": "Maximum detail for facial close-ups"},
      "torso": {"density": 1024, "unit": "texels_per_meter"},
      "extremities": {"density": 512, "unit": "texels_per_meter"}
    },
    "seam_placement": {
      "head": "inside hairline and behind ears — hidden from typical view angles",
      "torso": "inside armpits and seam lines of armor panels",
      "legs": "inside thigh and back of knee",
      "note": "All seams placed in areas not visible in typical camera angles or animation cycles"
    },
    "island_padding_texels": 4,
    "overlapping_allowed": false,
    "udim_target": "UDIM 1001–1004 (4 tiles total)"
  }
}
```

---

## 5. PBR MATERIAL ASSIGNMENT

```json
{
  "material_sets": [
    {
      "material_id": "MAT-001",
      "name": "samurai_skin",
      "workflow": "metalness-roughness PBR",
      "textures": {
        "base_color": {"resolution": "4096×4096", "format": "PNG", "color_space": "sRGB"},
        "normal": {"resolution": "4096×4096", "format": "PNG", "color_space": "linear"},
        "roughness": {"resolution": "2048×2048", "format": "PNG (R channel)", "color_space": "linear"},
        "metallic": {"resolution": "2048×2048", "format": "PNG (R channel)", "value_note": "0.0 — skin is not metallic"},
        "subsurface_scattering_mask": {"resolution": "2048×2048", "note": "Mask for SSS where skin is thin (ears, nostrils, lips)"}
      },
      "material_values": {
        "roughness_range": "0.55–0.75 (varies by region — forehead drier/rougher than cheek)",
        "metallic": 0.0,
        "subsurface_scattering": {"enabled": true, "radius_mm": 15, "color": "warm red-orange"}
      }
    },
    {
      "material_id": "MAT-002",
      "name": "samurai_lacquered_armor",
      "workflow": "metalness-roughness PBR",
      "textures": {
        "base_color": {"resolution": "4096×4096", "note": "Deep red lacquer #8B0000 with black shadow zones"},
        "normal": {"resolution": "4096×4096", "note": "Panel seam lines, rivets, battle damage"},
        "roughness": {"resolution": "2048×2048", "note": "High gloss lacquer: 0.05 fresh, 0.3 battle-worn"},
        "metallic": {"resolution": "1024×1024", "note": "Iron rivets = 1.0; lacquer panels = 0.0"}
      }
    },
    {
      "material_id": "MAT-003",
      "name": "samurai_katana_blade",
      "workflow": "metalness-roughness PBR",
      "material_values": {
        "base_color": "steel gray #8B9199 with subtle blue-gray tone at edge",
        "roughness": "gradient — 0.05 at cutting edge, 0.25 at spine, 0.4 at mune (back) for peened finish",
        "metallic": 1.0,
        "normal_detail": "hamon (temper line) pattern — irregular white mist pattern along edge",
        "emission": "none — steel does not glow"
      }
    }
  ]
}
```

---

## 6. RIGGING AND SKELETON HIERARCHY

```json
{
  "rig_specification": {
    "rig_type": "biped_humanoid",
    "skeleton_standard": "UE5 Mannequin-compatible naming convention",
    "total_bone_count": {
      "primary_skeleton": 72,
      "facial_rig_bones": 48,
      "total": 120,
      "note": "120-bone count allows facial animation blend shapes and finger articulation"
    },
    "naming_convention": "snake_case with prefix: root > pelvis > spine_01 > spine_02 > spine_03",
    "hierarchy": {
      "root": {
        "pelvis": {
          "spine_01": {
            "spine_02": {
              "spine_03": {
                "chest": {
                  "neck": {
                    "head": {
                      "children": ["facial_rig_root", "jaw", "eye_left", "eye_right"]
                    }
                  },
                  "clavicle_left": {
                    "upper_arm_left": {
                      "lower_arm_left": {
                        "hand_left": {
                          "children": ["finger bones — 4 fingers × 3 phalanges + thumb × 3"]
                        }
                      }
                    }
                  },
                  "clavicle_right": "mirror of clavicle_left hierarchy"
                }
              }
            }
          },
          "thigh_left": {
            "calf_left": {
              "foot_left": {
                "ball_left": null
              }
            }
          },
          "thigh_right": "mirror of thigh_left hierarchy"
        }
      }
    },
    "ik_setup": {
      "leg_ik": "two-bone IK with pole vector — standard biped leg IK",
      "arm_ik": "two-bone IK with pole vector — elbow direction control",
      "foot_ik": "foot roll with heel, ball, and toe controls",
      "spine_ik": "FK/IK blend — FK for animation, IK for physics interaction"
    },
    "facial_rig": {
      "system": "blend shapes (morph targets) + bone-driven corrections",
      "primary_shapes": [
        "brow_raise_left", "brow_raise_right", "brow_furrow",
        "eye_blink_left", "eye_blink_right", "eye_squint_left", "eye_squint_right",
        "nose_wrinkle", "cheek_puff_left", "cheek_puff_right",
        "mouth_open", "mouth_smile_left", "mouth_smile_right",
        "mouth_frown_left", "mouth_frown_right",
        "jaw_open"
      ],
      "arkit_compatibility": true,
      "note": "ARKit-compatible shapes enable Live Link face capture from iPhone"
    }
  }
}
```

---

## 7. ANIMATION-READY TOPOLOGY RULES

```json
{
  "animation_readiness": {
    "joint_resolution_guide": {
      "neck": "minimum 4 loops between head base and chest — allows full range of motion without creasing",
      "shoulder": "6 supporting loops in deltoid area — most complex joint",
      "elbow": "3 loops on flexion side, 2 on extension — asymmetric due to asymmetric motion",
      "wrist": "3 loops — allow pronation/supination",
      "hip": "4 loops in gluteal area — high-frequency animation zone",
      "knee": "3 loops on patella side",
      "ankle": "2 loops — primarily flexion/extension"
    },
    "cloth_and_accessory_simulation": {
      "cloth_regions": ["hakama (pleated trousers)", "obi (belt sash)", "haori lapels"],
      "cloth_resolution_faces": "2,000–4,000 per cloth element depending on complexity",
      "separation_from_body": "cloth meshes are separate objects — not part of body mesh",
      "collision_primitives": "simple capsule colliders on body for cloth sim efficiency"
    },
    "deformation_testing_poses": [
      "A-pose (rest pose)",
      "T-pose (rig bind pose)",
      "90° arm raise both sides",
      "full overhead reach",
      "90° knee bend",
      "full squat",
      "90° torso twist",
      "facial expression extremes — full smile, full frown, brow furrow"
    ]
  }
}
```

---

## 8. EXPORT SPECIFICATIONS

```json
{
  "export_specifications": {
    "primary_format": {
      "format": "FBX",
      "version": "FBX 2020 (ASCII or binary)",
      "target": "Unreal Engine 5",
      "include": ["mesh", "skeleton", "bind pose", "LODs", "blend shapes"],
      "exclude": ["lights", "cameras", "constraints", "deformers (bake before export)"]
    },
    "secondary_format": {
      "format": "GLTF 2.0 / GLB",
      "target": "web deployment, Three.js, Babylon.js",
      "include": ["mesh", "PBR materials", "skeleton", "animations"],
      "compression": "Draco mesh compression recommended",
      "texture_format": "KTX2 with Basis Universal compression for web"
    },
    "naming_convention": {
      "mesh_prefix": "SM_ (static mesh), SK_ (skeletal mesh), CH_ (character)",
      "texture_prefix": "T_",
      "material_prefix": "M_",
      "skeleton_prefix": "SK_",
      "example": "SK_Samurai_Warrior_Hero_LOD0.fbx",
      "case_convention": "PascalCase for file names; snake_case for bones"
    },
    "file_organization": {
      "folder_structure": [
        "Characters/Samurai_Warrior/",
        "Characters/Samurai_Warrior/Meshes/",
        "Characters/Samurai_Warrior/Textures/",
        "Characters/Samurai_Warrior/Materials/",
        "Characters/Samurai_Warrior/Animations/",
        "Characters/Samurai_Warrior/Rigs/"
      ]
    }
  }
}
```

---

## 9. GAME-READY vs CINEMATIC ASSET COMPARISON

| Specification | Game-Ready (UE5) | Cinematic (Film) |
|---|---|---|
| Polygon count | 15,000–75,000 tris | Unlimited (subdivision) |
| Texture resolution | 2K–4K per UDIM | 8K–16K per UDIM |
| Texture type | Baked PBR maps | Procedural + multi-layer |
| Displacement | Normal map only | True geometric displacement |
| Cloth | Simulated at runtime | Pre-simulated, cached |
| Hair | Cards or grooms (Unreal) | Strand-based, fully simulated |
| LODs required | Yes (4 levels) | No |
| Bone count | 72–120 | 200–500+ |
| Render time per frame | 0.016s (60fps real-time) | 2–60 minutes |

---

## 10. ASSET NAMING CONVENTIONS

```json
{
  "naming_standards": {
    "file_naming": {
      "pattern": "[PREFIX]_[AssetName]_[Variant]_[LOD].[ext]",
      "examples": [
        "SK_Samurai_Hero_A_LOD0.fbx",
        "T_Samurai_Hero_Skin_BaseColor.png",
        "M_Samurai_Lacquer_Armor.mat",
        "ANI_Samurai_Idle_Combat_01.fbx"
      ]
    },
    "prefix_standards": {
      "SK": "Skeletal Mesh",
      "SM": "Static Mesh",
      "T": "Texture",
      "M": "Material",
      "MI": "Material Instance",
      "ANI": "Animation",
      "BP": "Blueprint (UE5)",
      "PS": "Particle System",
      "SND": "Sound asset",
      "FX": "Visual Effect"
    },
    "version_control": {
      "in_progress": "append _WIP",
      "review_pending": "append _RC1, _RC2",
      "approved": "no suffix",
      "deprecated": "append _DEPRECATED — do not delete until project delivery"
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
