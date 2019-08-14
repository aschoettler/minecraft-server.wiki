# Info on using mods

**Server info:**

My server runs [Paper](https://papermc.io/) for Minecraft 1.13.2

Mods list:
- FAWE (Fast Asynchronous World Edit)
- WorldEditSelectionVisualizer
- VoxelSniper
- Multiverse 2.0
- EssentialsX

# FAWE (Fast Asynchronous World Edit)
* **[Main wiki](https://github.com/boy0001/FastAsyncWorldedit/wiki)**
* [Patterns](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns)
  * A Pattern is a block or combination of blocks which get placed in the world or fill some region. Commands like `set`, `sphere` and others accept patterns to specify what material(s) should be used for construction.
  * An example pattern to place obsidian and glowstone is `10%obsidian,90%glowstone`. Another is `piston[facing=east]`.
  * Advanced patterns using # can modify block data instead of whole blocks, or even have different behavior depending on whether or not a mask is matched.
* [Masks](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list)
  * A Mask is like a filter that specifies a set of blocks that a command should apply to.
  * the `copy` command can accept a mask argument to filter which blocks are actually copied; most construction commands (eg, `replace`), use a mask to decide whether or not a block should be changed.
  * Ex: To create a hemisphere above ground, use the pattern called `#mask` to only change air blocks: 
    * `//hsphere #mask[0][sea_lantern][#existing] 10`
* [Brushes](https://github.com/boy0001/FastAsyncWorldedit/wiki/Brushes)


# Multiverse 2
* **[Multiverse-Wiki](https://github.com/Multiverse/Multiverse-Core/wiki)**

# EssentialsX
* **[Wiki](https://github.com/EssentialsX/Essentials/wiki)**
* Customize your chat colors:
  * `/nick &aBob` will make "Bob" your nickname using the formatting code `&a`
  * Use [this page](https://minecraft.gamepedia.com/Formatting_codes) to see formatting codes but **be sure** to use `&` instead of `§` to change your nickname color.
