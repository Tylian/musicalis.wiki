# Musicalis: The Dynamics of Sound
A music-based mod that will revolve around crafting magical instruments with various effects.

## Instrument Crafting
An instrument is composed of 3 parts: The instrument blueprint/base, the material and a catalyst.

The base sets the type of instrument, which determines how the effect of the instrument is applied.
The material sets the material the instrument is made of, which augments the range/potency/efficiency.
The catalyst, which contains the effect to apply.

The item name will be a combination of the material and instrument, while the catalyst will be shown in the tooltip:
> Bronze Horn  
> Blazing

Basic Instruments will be crafted in an Instrument Forge. The Instrument Forge takes a base material, a pattern and optionally any burnables if the material is flagged as having to be melted. Once the process is complete it'll spit out a basic instrument.

Basic instruments need to be enchanted with a catalyst before they're usable. This will require a ritual of some sort probably. Might also change based on the catalyst. (Rub this on it then throw it in lava?)

Instrument types:
 - Horns affect an area centered around the caster after a charge up period, which can be released early for a lesser effect.
 - Flutes shoot a projectile.
 - Marimba: Random area(s) around caster.
 - Ocarina: ???

Catalyst effects:
 - Grass: Breaks grass.
 - Digging: Breaks blocks lower than a specific hardness.
 - Blazing: Lights fires.
 - Recall: First use marks a position. Subsequent uses teleport you to the marked area, using Flow based on distance.

## Flow
The mod will contain a resource called "Flow". Flow is a person's capability to utilize magic in the mod, and works like an overheat system. The more you use magic the more flow you get, and you can not have more than your maximum flow or you can't use magic.
Flow's maximum will be increased as you use magic. The more you use magic, the more you'll be able to use magic. A person's flow will decrease by a percentage every tick, meaning the more flow you have the more frequent and powerful magic you can use.

Current theory: Start with 20 flow. Flow will increase by 1 every time you use an amount equal to your maximum, and it doesn't have to be all at once.