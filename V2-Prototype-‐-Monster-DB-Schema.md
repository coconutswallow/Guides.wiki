
## Supabase Table

Column Name | Type | Nullable | Description
-- | -- | -- | --
id | uuid | No | Primary Key (Default: gen_random_uuid())
title | text | Yes | Promoted column for search/sorting.
cr | text | Yes | Promoted for filtering.
type | text | Yes | Promoted for filtering.
size | text | Yes | Promoted for filtering.
alignment | text | Yes | Promoted for filtering.
image | text | Yes | URL storage.
content | jsonb | No | Stores the full JSON state (The schema above).
user_id | uuid | No | Foreign Key to auth.users.
status | text | No | Enum: draft, pending, approved, rejected.
version | int4 | No | Defaults to 1. Increments on edits to approved items.
original_id | uuid | Yes | Self-referencing Foreign Key. Used for version history.
updated_at | timestamptz | No | ISO Date string.

</body></html><!--EndFragment-->
</body>
</html>


### Contents JSON

```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Full Monster State",
  "description": "The complete JSON object stored in the 'content' column, based on monster-generator.js",
  "type": "object",
  "properties": {
    "layout": { "type": "string", "default": "statblock" },
    "title": { "type": "string", "default": "" },
    "cr": { "type": ["string", "number"], "default": "" },
    "size": { "type": "string", "default": "Medium" },
    "type": { "type": "string", "default": "Beast" },
    "alignment": { "type": "string", "default": "Unaligned" },
    "category": { "type": "string", "default": "2014 Fair Game" },
    "creator": { "type": "string", "default": "" },
    
    "image": { "type": "string", "default": "" },
    "image_credit": { "type": "string", "default": "" },
    "description": { "type": "string", "default": "" },
    
    "ac": { "type": ["string", "number"], "description": "Armor Class" },
    "hp": { "type": ["string", "number"], "description": "Hit Points" },
    "speed": { "type": "string", "description": "e.g., '30 ft., fly 60 ft.'" },
    
    "str": { "type": "integer", "default": 10 },
    "dex": { "type": "integer", "default": 10 },
    "con": { "type": "integer", "default": 10 },
    "int": { "type": "integer", "default": 10 },
    "wis": { "type": "integer", "default": 10 },
    "cha": { "type": "integer", "default": 10 },
    
    "strSave": { "type": "string" },
    "dexSave": { "type": "string" },
    "conSave": { "type": "string" },
    "intSave": { "type": "string" },
    "wisSave": { "type": "string" },
    "chaSave": { "type": "string" },
    
    "skills": { "type": "string" },
    "damageResistances": { "type": "string" },
    "damageImmunities": { "type": "string" },
    "conditionImmunities": { "type": "string" },
    "senses": { "type": "string" },
    "languages": { "type": "string" },
    
    "traits": { "$ref": "#/definitions/abilityArray" },
    "actions": { "$ref": "#/definitions/abilityArray" },
    "reactions": { "$ref": "#/definitions/abilityArray" },
    "bonusActions": { "$ref": "#/definitions/abilityArray" },
    "legendaryActions": { "$ref": "#/definitions/abilityArray" },
    
    "legendaryActionDescription": { "type": "string" },
    "lairActions": { "type": "string" },
    "regionalEffects": { "type": "string" },
    "additionalInfo": { "type": "string" }
  },
  "definitions": {
    "abilityArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": { "type": "string" },
          "description": { "type": "string" }
        },
        "required": ["name", "description"]
      }
    }
  }
}
```