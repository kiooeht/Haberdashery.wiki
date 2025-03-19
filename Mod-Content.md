Other mods can include custom content for Haberdashery to use. Doing so is as easy as creating a `haberdashery` folder in the root of your mod's resources and copying the structure used by Haberdashery [here](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery). This page explains the structure and files.

* `haberdashery/`
  * [Attachment Files](#attachment-files)
  * `audio/`
    * [Custom Audio](#custom-audio)
  * `cursors/`
    * [Custom Cursors](#custom-cursors)
  * `masks/`
    * [Masks](#masks)
  * `skeletons/`
    * [Skeletons](#skeletons)

## Attachment Files
See [Attachment Files](Attachment-Files).

## Custom Audio
Haberdashery will automatically load sound files in the `audio/` subdirectory by reading `.json` files of the following format:
```json
{
  "id": "${modID}:SOZU",
  "file": "sozu.ogg",
  "preload": false
}
```
* `"id"` ID for the sound effect, this should be mod id prefixed like usual as it gets registered via BaseMod's audio registration system.
* `"file"` The filename of the actual audio file, relative to the json file.
* `"preload"` Whether or not to preload the audio file into memory. If true, it will be loaded during game startup, if false, it will be loaded the first time the sound is played.

## Custom Cursors
```json
{
  "character": "DEFECT",
  "image": "defectHand.png",
  "type": "HAND",
  "size": [64, 64],
  "hotspot": [34, 36]
}
```
TODO

## Masks
Masks are 8-bit greyscale images matching the size of the relic image they are intended to mask (normally 128x128 or 256x256 if using large relic art). Masks can be created with the [Mask Editor](Editor-Controls#mask-edit-controls) inside the Attachment Editor in game. Note that the Mask Editor creates masks using only pure white and pure black, if you want to use greys to get softer mask edges, you can edit your masks in an image editor of your choice.

## Skeletons
Relics can be animated by creating a custom Spine animation in Spine or DragonBones. Each animation should be in a separate subdirectory. The animation json file must be called `skeleton.json` and the atlas file must be called `skeleton.atlas`. If the animation only uses the single relic image (ie. after exporting, `skeleton.png` is identical to the original relic image), you do not need to include the atlas or png files, instead set `useRelicAsAtlas` to `true` in the attachments file (as explained [here](TODO)).
```
skeletons/
  MyRelic/
    skeleton.atlas
    skeleton.json
    skeleton.png
  MyOtherRelic/
    skeleton.json
```

### Custom Animation Events
Haberdashery animated relics support a few custom event types, as follows:
* `drawOrder`
  * Changes where this relic appears in the character's draw order.
  * Possible arguments are `front` and `back`.
  * Example: [Orbit](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery/skeletons/Orbit)
* `sfx`
  * Allows an animation to play a sound effect.
  * Argument should be the id of the sound effect.
  * Example: [Sozu](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery/skeletons/Sozu)
* `vfx`
  * Allows spawning a visual effect on the relic.
  * Argument is a vfx name defined in the [Attachment](Attachment-Files) using this animation.
  * Example: [Bag of Marbles](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery/skeletons/BagOfMarbles)
* `onFlash`
  * Causes actions to resume when using an onFlash animation (see: TODO).
  * Argument must be `continue`.
  * Example: [Inserter](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery/skeletons/Inserter)