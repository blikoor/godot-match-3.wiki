**[Home](https://github.com/blikoor/godot-match-3/wiki)>Notes>[Part-4](https://github.com/blikoor/godot-match-3/wiki/Part-4)**

# Part-4: Filling the board

## Deviations

__grid.gd__
1. Create an array named '~possible_pieces~' ➨ 'possible_tiles' as indicated in the tutorial.

## Summary

[__Resources__](https://godot-es-docs.readthedocs.io/en/latest/getting_started/step_by_step/resources.html)<br />
Resources are data containers that can be saved inside scenes or as individual files. Anything Godot saves or loads from disk is a resource. It can be a scene, image, script, texture, mesh, animation, audio, font, translation, etc. They don’t do anything on their own, instead nodes use the data contained in these resources. When the engine loads a resource from disk, it only loads it once. Resources can be loaded while the scene is already running with the *load() function* or before the scene is running with the *preload() function*. Read below about *background loading* of resource.

### Terminology

__Helper functions__<br />
A helper function is a way to reduce complexity within other functions. For example, if you had a computation that needed to be made frequently within other functions, you might make a helper function which returns that computation and embed that function wherever you need it.

#### More information

- [Background loading](https://godot-es-docs.readthedocs.io/en/latest/tutorials/io/background_loading.html)

- [GDScript basics](https://docs.godotengine.org/en/latest/getting_started/scripting/gdscript/gdscript_basics.html)

- [floor() function](https://docs.godotengine.org/en/latest/classes/class_@gdscript.html#class-gdscript-floor)

- [Random Number Generator](https://docs.godotengine.org/en/latest/classes/class_randomnumbergenerator.html)

- [Vector2](https://docs.godotengine.org/en/latest/classes/class_vector2.html)
