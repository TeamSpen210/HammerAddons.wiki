# Unified FGD Alterations 
The FGD syntax used in this repository is enhanced compared to Valve's format with a number of changes. This allows the same set of definitions to adapt to different game branches, and accurately describe the type of each keyvalue. The primary change is to allow defining "tags" for each of the various properties in an entity, inside squarebrackets:

```js
@PointClass base(Base1, Base2) helper1() helper2() = classname: "Description"
	[
	keyvalue[tag1, tag2](integer) : "Pretty Name" : 0
	keyvalue2[tag3](choices) : "Choices Keyvalue" : 0 =
		[
		0: "Option 1"
		1: "Option 2"
		2: "Extra Option" [tag]
		3: "Removed Option" [!tag]
		]
	input Input[tag](void) : "Description"
	output Output[tag](void) : "Description"
	]
```

All tags are optional, but if present they allow only outputting the associated section if the tags are met. Names can appear multiple times with different tags specified, to allow you to swap between two options. In this case the tagged value overrides the untagged value.

## Tag prefixes
Each tag is a comma-separated list of names which must be satisfied to add the associated section. Several prefixes can be placed before the name to change how it behaves:

* `tag`: For unprefixed tags, at least 1 of them must be true to succeed. For example, `[EP1, EP2]`would match either Episode.
* `+tag`: This specifies that this tag must be present to succeed. For example `[L4D, L4D2, ASW, +flower]` would match any of those three games plus the `flower` feature.
* `-tag`, `!tag`: This specifies that the tag must not be present. For example, `[!P2]` would match any game other than Portal 2.

## Available Tags
Tags mainly are used to match the specific game which will be exported, as well as a few special names:

*  `HL2`, `EP1`, `EP2`, `TF2`, `P1`, `L4D`, `L4D2`, `ASW`, `P2`, `INFRA`, `CSGO`, `SFM`: These match the associated games.
*  `SINCE_<game>`: This tag matches the specified game, plus any game which released after it (based on the above list). So `since_L4D` will succeed for Left 4 Dead 2, Portal 2, etc.
*  `UNTIL_<game>`: This tag will match any game released before the specified game (based on the above list). This allows specifying features removed in a specific game.
* `MBASE`: Specifies features exclusive to [Mapbase](://www.moddb.com/mods/mapbase) - should be used in conjunction with`HL2` or `EP1, EP2`, as appropriate.
* `INSTANCING`: Specifies engines which support `func_instance` - which has been backported to several games.
* `INST_IO`: Specifies engines which additionally support `func_instance_io_proxy`.
* `VSCRIPT`: Specifies engines which support VScript.
* `PROP_SCALING`: Specifies engines which suppport the "prop scale" option on  `prop_static`.
* `SRCTOOLS`: Should be used for options/entities requiring the postcompiler to function.
* `PROPPER`: Set on all the pseudo-entities used for Propper support.
*  `ENGINE`: This tag is used for some very special situations, see [below](#the-engine-tag).

## Additional "helpers"
The syntax uses two additional `helper()` commands in the header of entities. Neither are inherited through `base()`.

* `appliesto(tag1, tag2)`: This allows specifying tags for an entire entity, removing it it from the output FGD for games that do not match. For base classes that fail this check, they will also not be exported and will be stripped from any entities that had inherited from them. This allows adding/removing a set of helpers or keyvalues.
* `autovis(vigroup1, visgroup2, visgroup3, ...)`: This helper provides an easier method to specify a nested set of auto-visgroups an entity will be placed in. First, an implied `Auto` group is added to the beginning if not already present. Then each group is nested successively in the previous, with the entity added to all of them. For example, `autovis(Auto, Entities, Point Entities, Filters)` might be appropriate for a filter entity.

## The `ENGINE` tag
The `ENGINE` tag is used for a number of special purposes, mainly to indicate if the actual game itself does or does not use a keyvalue - as opposed for it being there for compilers or other uses. This is used by parts of the postcompiler to know that it can ignore or specially handle these options.  It is used as follows:

* `choices` is not really a data type keyvalues can have - it merely provides a number of preset strings. So the compiler can know what the real type of the value is, all `choices` values should have a `[ENGINE]`-tagged copy of the keyvalue with a real type and default value. 
* `appliesto(-engine)` is used to indicate so-called "internal" entities like `func_detail` that are removed during compilation, and so don't appear ingame. This allows code to know that it not appearing in game dumps is fine.
* `appliesto(engine)` can be used to define "hidden" entities which do exist, but aren't usually placed by a mapper directly. For example the `player` entity would be marked this way. This prevents it from being exported into the normal FGD. 


