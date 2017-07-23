As of Minecraft 1.12, this mod introduces certain advancement criteria types. These can be used to define custom advancements that are triggered on custom events.

More criteria types can be found on the [Cyclops Core wiki](https://github.com/CyclopsMC/CyclopsCore/wiki/Advancements).

## Box of Eternal Closure Capture

* JSON Key: `evilcraft:box_of_eternal_closure_capture`
* JSON Value: `entity`
* Trigger: When a player captures an entity with a Box of Eternal Closure.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "evilcraft:box_of_eternal_closure_capture",
        "entity": {
          "type": "minecraft:player"
        }
    }
  }
}
```

## Distort

* JSON Key: `evilcraft:distort`
* JSON Value: `entity`, `min_entities`
* Trigger: When a player uses a Mace of Distortion
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "evilcraft:distort",
        "min_entities": 10,
        "entity": {
          "type": "minecraft:player"
        }
    }
  }
}
```

## Fart

* JSON Key: `evilcraft:fart`
* Trigger: When a player farts.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "evilcraft:fart"
    }
  }
}
```

## Necromance

* JSON Key: `evilcraft:necromance`
* JSON Value: `entity`
* Trigger: When a player uses a Necromancer Staff on an Entity.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "evilcraft:necromance",
        "entity": {
          "type": "minecraft:sheep"
        }
    }
  }
}
```