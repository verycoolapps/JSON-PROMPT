# Game Development and Interactive Worlds Intelligence
## JSON PROMPT — FILE 24

> *A game is not a movie you watch. It is a world you inhabit. Every design decision must serve the player's experience of agency, challenge, and meaning.*

---

## 1. GAME CONCEPT SPECIFICATION

```json
{
  "game_concept": {
    "title": "ZODIAC THRONE — Realm of the Twelve Guardians",
    "genre": "Fantasy JRPG with tactical turn-based combat",
    "platform_primary": "PC (Steam), PlayStation 5",
    "platform_secondary": "Nintendo Switch (optimization required)",
    "target_audience": {
      "primary": "JRPG enthusiasts, ages 16–35",
      "secondary": "Mythology/astrology enthusiasts; strategy game players",
      "ESRB_target": "T (Teen) — fantasy violence, mild language"
    },
    "core_fantasy": "Awakening 12 cosmic warriors — each embodying a zodiac constellation — to prevent the collapse of celestial order",
    "core_loop": {
      "explore": "Navigate a world divided into 12 Zodiac Realms, each reflecting its guardian's element and personality",
      "encounter": "Turn-based tactical combat with constellation-alignment mechanics",
      "strengthen": "Level guardians, unlock constellation abilities, forge elemental alliances",
      "discover": "Uncover the lore of each realm, the history of the celestial war, the truth of the player's origin"
    },
    "session_length_target_minutes": 45,
    "total_playthrough_hours": {"minimum": 40, "maximum_completionist": 100}
  }
}
```

---

## 2. WORLDBUILDING

```json
{
  "worldbuilding": {
    "world_name": "ASTRALITH",
    "cosmology": {
      "creation_myth": "The Twelve Constellations were woven from the first starlight by the Celestial Weaver. Each constellation was given a guardian — a being of cosmic energy — to maintain the balance of its realm.",
      "current_crisis": "The Seventh Constellation (Libra) has gone dark. Its guardian, Aequa the Scale-Keeper, has fallen. The balance fractures. The other guardians weaken.",
      "player_role": "The Starborn — a human child of prophecy who can Channel: temporarily merge consciousness with any Guardian"
    },
    "geography": {
      "world_structure": "12 interconnected Zodiac Realms surrounding the Celestial Nexus at the world's center",
      "realms": [
        {
          "realm_id": "ZR-01",
          "name": "Infernum Flats",
          "zodiac": "Aries",
          "element": "Fire",
          "biome": "Volcanic badlands, ash desert, lava rivers",
          "guardian": "Aries-01 — see characters section",
          "aesthetic": "Red and black; perpetual volcanic twilight; aggressive angular architecture",
          "gameplay_focus": "Introduction to combat; teaching aggression and momentum mechanics"
        },
        {
          "realm_id": "ZR-02",
          "name": "The Fertile Depths",
          "zodiac": "Taurus",
          "element": "Earth",
          "biome": "Deep underground caverns with bioluminescent flora; underground seas",
          "guardian": "Taurus-02 — see characters section",
          "aesthetic": "Deep greens and golds; warm amber bioluminescence; heavy stone architecture",
          "gameplay_focus": "Resource gathering; slower puzzle-focused exploration; patience mechanics"
        }
      ],
      "celestial_nexus": {
        "description": "The world's center — a floating continent above the cloud layer, where all 12 Realm paths converge",
        "function": "Final dungeon access point; guardian meeting place; alignment ritual location",
        "aesthetic": "White marble, starlight pools, geometry of perfect mathematical proportions"
      }
    }
  }
}
```

---

## 3. THE 12 GUARDIAN SYSTEM

```json
{
  "guardian_roster": [
    {
      "guardian_id": "G-01",
      "name": "Ignar, the Ram's Charge",
      "zodiac": "Aries",
      "archetype": "Berserker Vanguard",
      "appearance": {
        "form": "Humanoid warrior, 2.1m tall, muscular beyond realistic human proportion",
        "distinctive_features": "Ram horns erupting from forehead (obsidian, gold-tipped); eyes burning amber-red; volcanic cracks in skin emit faint orange light",
        "armor": "Layered magma-forged plate; perpetually cooling and re-heating; no cape — movement unrestricted",
        "weapon": "Greatshield that also functions as a battering ram; shield face is a stylized ram skull"
      },
      "stats_at_level_50": {
        "hp": 4200,
        "atk": 185,
        "def": 90,
        "spd": 95,
        "mag": 40,
        "res": 60
      },
      "ability_set": [
        {
          "ability_name": "Rampage Charge",
          "type": "physical",
          "target": "single_enemy",
          "cost": "30 Momentum (see Momentum system)",
          "description": "Charge forward dealing 250% ATK damage; if target HP < 30%, deal additional 50% damage",
          "cooldown_turns": 3
        },
        {
          "ability_name": "Volcanic Aura",
          "type": "buff",
          "target": "self",
          "description": "Gain BURNING SHELL — reflect 25% of physical damage received for 3 turns",
          "cooldown_turns": 5
        },
        {
          "ability_name": "CONSTELLATION BURST — Ram's Fury",
          "type": "ultimate",
          "target": "all_enemies",
          "cost": "Full Constellation Gauge (100 stars)",
          "description": "Call down meteor shower — 3 impacts, each dealing 180% ATK. Final impact stuns all enemies for 1 turn.",
          "animation": "Constellation Aries lights the sky; ram-shape meteor descends"
        }
      ],
      "passive": {
        "name": "First Blood",
        "description": "On first combat turn, Ignar's ATK +40% and cannot be interrupted"
      },
      "narrative_role": "First guardian recruited; teaches player core combat; character arc about channeling rage into purpose rather than destruction",
      "recruitment_condition": "Complete Infernum Flats main quest; defeat the Ash Titan boss"
    }
  ]
}
```

---

## 4. COMBAT SYSTEM

```json
{
  "combat_system": {
    "turn_structure": "Initiative-based turn order — displayed as timeline at top of screen",
    "initiative_calculation": "Each character SPD stat determines position in turn queue; recalculated each round",
    "player_party": {
      "size": "Starborn + 3 active guardians (4 total); 9 additional guardians on bench",
      "switching": "Bench switch costs 1 turn"
    },
    "action_types": {
      "ATTACK": "Basic physical attack — no cost, always available",
      "ABILITY": "Uses Momentum (passive resource); each guardian has unique cost",
      "CHANNEL": "Starborn merges with one guardian — that guardian moves every turn for 3 turns; massive damage boost",
      "ITEM": "Uses one of limited inventory slots; no turn cost for Starborn on item use",
      "DEFEND": "Reduce incoming damage 50% until next turn; builds +10 Momentum"
    },
    "momentum_system": {
      "description": "Each guardian has a Momentum gauge (0–100). Builds through damage dealt and received. Abilities cost Momentum.",
      "build_rate": {
        "per_basic_attack_dealt": 15,
        "per_damage_received": 10,
        "per_DEFEND_action": 10
      },
      "note": "Momentum incentivizes aggressive play — hiding prevents Momentum gain"
    },
    "constellation_gauge": {
      "description": "Shared party gauge (0–100 stars). Builds when any party member deals damage.",
      "build_rate": "1 star per 1% of enemy max HP dealt in damage",
      "use": "Any guardian can spend 100 stars for CONSTELLATION BURST (ultimate)"
    },
    "elemental_system": {
      "elements": ["Fire", "Earth", "Air", "Water", "Lightning", "Ice", "Shadow", "Light", "Metal", "Wood", "Void", "Cosmic"],
      "affinity_chart": "12-element wheel; adjacent elements have affinity bonus (+25%); opposed elements have weakness penalty (+50% from opposite)",
      "note": "Full element affinity chart in appendix"
    },
    "difficulty_scaling": {
      "EASY": "Enemy stats ×0.7; hints shown; CHANNEL recharge faster",
      "NORMAL": "Base stats",
      "HARD": "Enemy stats ×1.4; enemy AI uses CONSTELLATION BURST more aggressively",
      "ZODIAC": "Enemy stats ×2.0; no hints; guardian death is permanent in this run"
    }
  }
}
```

---

## 5. LEVEL DESIGN SPECIFICATION

```json
{
  "level_design": {
    "structure": "World map → Realm hub → Dungeon zones → Boss arena",
    "pacing_principle": "Every 10–15 minutes, an encounter/discovery/revelation. Never 20+ minutes without meaningful event.",
    "zone_template": {
      "introductory_zone": {
        "length_minutes": 15,
        "encounters": 3,
        "discovery_points": 2,
        "purpose": "Establish realm aesthetic; introduce realm-specific gameplay mechanic; reach first checkpoint"
      },
      "exploration_zone": {
        "length_minutes": 30,
        "encounters": 7,
        "discovery_points": 5,
        "side_areas": 2,
        "purpose": "Main questline progress; optional content for lore and rewards; introduce midboss"
      },
      "dungeon_zone": {
        "length_minutes": 45,
        "encounters": 12,
        "puzzle_rooms": 3,
        "boss_arena": 1,
        "purpose": "Culmination of realm; test all mechanics introduced in realm; guardian recruitment"
      }
    },
    "encounter_design": {
      "encounter_density": "1 encounter per 3–4 minutes average exploration time",
      "encounter_types": {
        "normal": "1–3 enemies; test basic mechanics; 70% of encounters",
        "elite": "1–2 enhanced enemies with special mechanics; 20%",
        "treasure_room": "No combat; discovery reward; 5%",
        "ambush": "Enemy triggers first; combat at disadvantage; 5%"
      }
    }
  }
}
```

---

## 6. PROGRESSION SYSTEM

```json
{
  "progression": {
    "experience": {
      "source": "Combat — base XP per enemy; bonus XP for finishing with CONSTELLATION BURST",
      "distribution": "All party members receive full XP; bench members receive 50%",
      "level_cap": 99
    },
    "stat_growth": {
      "method": "Per-level stat gain based on guardian's growth rates",
      "example_ignar_growth": {
        "hp": "+40 per level",
        "atk": "+3 per level",
        "def": "+1.5 per level",
        "spd": "+1.5 per level",
        "mag": "+0.5 per level"
      }
    },
    "skill_tree": {
      "structure": "Constellation-shaped skill tree — 12 nodes arranged in guardian's zodiac pattern",
      "currency": "Stardust — earned from combat and exploration",
      "nodes": {
        "inner_ring": "Passive stat boosts",
        "middle_ring": "Ability upgrades (increase damage, reduce cooldown)",
        "outer_ring": "New abilities and constellation burst upgrades"
      }
    },
    "equipment": {
      "slots": ["weapon", "armor", "accessory_1", "accessory_2"],
      "crafting": "Materials gathered from realm exploration; smithed at Nexus forge",
      "sets": "Collecting 3 pieces from same realm grants set bonus"
    }
  }
}
```

---

## 7. TECHNICAL SPECIFICATIONS

```json
{
  "technical": {
    "engine": "Unreal Engine 5.4",
    "rendering": {
      "pc": {
        "target_resolution": "1920×1080 to 4K dynamic",
        "target_framerate": 60,
        "features": ["Lumen global illumination", "Nanite virtualized geometry", "DLSS 3 / FSR 3"]
      },
      "ps5": {
        "target_resolution": "1440p with checkerboard upscale to 4K",
        "target_framerate": 60,
        "features": ["Lumen", "DualSense haptic feedback for collision impacts"]
      },
      "switch": {
        "mode_docked": "900p 30fps",
        "mode_handheld": "720p 30fps",
        "features": "Baked lighting only; Nanite disabled; reduced draw distance"
      }
    },
    "audio": {
      "music_system": "Adaptive music — dynamic stem mixing; combat vs exploration vs cutscene layers",
      "sfx": "Fmod or Wwise for real-time mixing and 3D audio positioning",
      "voice_acting": "Full English VO for main story; Japanese VO as purchasable DLC pack",
      "language_support": "Text/subtitle localization: English, Japanese, Korean, Simplified Chinese, Traditional Chinese, Spanish, French, German, Portuguese-BR, Indonesian"
    },
    "save_system": {
      "auto_save": "On zone entry; on significant story event; on rest point",
      "manual_save": "Available from any rest point and world map",
      "cloud_save": "Steam Cloud; PS5 cloud; local backup"
    }
  }
}
```

---

*JSON PROMPT v2.0.0 — VeryCoolApps (PT. Agra Karya Digital)*
*© 2024 All Rights Reserved. www.vcadeveloper.com*
