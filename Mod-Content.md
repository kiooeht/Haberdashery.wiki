Other mods can include custom content for Haberdashery to use. Doing so is as easy as creating a `haberdashery` directory in the root of your mod's resources and copying the structure used by Haberdashery [here](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery). This page explains the structure and files.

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
The `haberdashery/` directory should contain `.json` files that define any relic attachments.

Details about the format of attachment files can be found on the [Attachment Files](Attachment-Files) page.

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
Custom hand and grab cursors are used when drag and dropping relics onto the character when a player is decided which relic to display when they have multiple relics that cannot all be displayed at the same time (e.g. you can't display both Runic Dome and Cultist Mask because they both cover the character's head). Haberdashery includes custom cursors for the base game characters. You may make custom cursors for your own character(s) by creating cursor images and accompanying json files.
```json
{
  "character": "DEFECT",
  "image": "defectHand.png",
  "type": "HAND",
  "size": [64, 64],
  "hotspot": [34, 36]
}
```
* `"character"` The name of the character's `PlayerClass` enum.
* `"image"` The filename of the cursor image file, relative to the json file.
* `"type"` The cursor type, either `HAND` or `GRAB`.
* `"size"` The size to render the cursor at. Usually the same size as the image.
  * The base game and Haberdashery cursors are 64x64, but a cursor can be any size.
* `"hotspot"` The point on the image where interactions occur from (i.e. the position where your cursor really is), measured from the top-left corner of the image.

Adding custom cursors for your custom character(s) is not required, if you do not include your own Haberdashery includes a generic fallback shown here (the hotspot is highlighted with a red cross for demonstration purposes):

![genericHandHotspot](https://github.com/user-attachments/assets/554d2d32-d0ed-4af1-9e54-98fc00601512)
![genericGrabHotspot](https://github.com/user-attachments/assets/c2da16cc-3296-4b77-8c55-fa2a446a15d0)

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