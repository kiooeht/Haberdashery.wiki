While the [in game editor](Editor-Controls) can be used for creating most relic attachments, some features of relic attachments are only accessible by manually editing the json.

While making manual edits of the local files (i.e. the files in the haberdashery directory in your Slay the Spire directory), you can use the [console command](Console-Commands) `haberdashery reload` to reload and update the attachments from file, so you can see your changes without closing and reopening the game.

# Shared Relics
The character the attachments are for is defined can be replaced with `HABERDASHERY_SHARED` to make relic attachments that work for all characters.
Any character specific attachments override any shared attachments for the same relics.

**Example:**
```json
{
  "HABERDASHERY_SHARED": {
    "Runic Pyramid": {
```

# Features

* `"noFlipRoot"` `true` or `false`; if true, won't flip the relic when they player model is flipped (i.e. during the Spire Shield and Spear fight).
* `"hideSlotNames"` Array of slot names that should be hidden by this relic.
* `"requiredSlotNames"` Array of slot names. If any of the slots have been hidden by another relic, this relic will not be displayed.
* `"exclusionGroup"` Name of a group, can be named anything. Only one relic per exclusion group can be displayed at once. If a player has multiple relics in the same exclusion group, they gain access to a screen to select which relic to display.
* `"drawOrder"` A [DrawOrder](#draworder).
* `"skeleton"` A [SkeletonInfo](#skeletoninfo).

## DrawOrder
Draw order is normally designated by a slot name and z-index. Z-index determines the draw order between relics that share the same slot name.

You can replace the slot name with a special slot of `FRONT`, `BACK`, or `SHADOW`. Special slots are mostly used for the shared relics, as slot names are character specific.
* `FRONT` Relic is added to the draw order in front of the character.
* `BACK` Relic is added to the draw order behind the character.
* `SHADOW` Relic is added to the draw order behind the character but in front of the character's shadow (requires character model has a slot named `shadow`).

**Examples:**
```json
"drawOrder": {
  "slotName": "eye",
  "zIndex": -3
},
```
```json
"drawOrder": {
  "specialSlot": "FRONT",
  "zIndex": 2
},
```

## SkeletonInfo
* `"name"` Name of the subdirectory in the `skeletons/` subdirectory that the animation skeleton files are located in.
* `"useRelicAsAtlas"` `true` or `false`; if true, you do not need to include a `.atlas` or `.png` file with the skeleton. Instead the relic's normal art will be used.
* `"animations"` Array of [AnimationInfos](#animationinfo) to play.
* `"onFlash"` A [OnFlashInfo](#onflashinfo).
* `"onStance"` Map of Stance IDs to [AnimationInfos](#animationinfo).
* `"boneTransforms"` Array of [BoneTransforms](#bonetransform).
* `"vfx"` Map of IDs to [VfxInfos](#vfxinfo).

### AnimationInfo
Each animation can be defined by just its name or as a JSON object to add some extra parameters for the animation. If multiple animations are specified, all are played at once, overlapping.
* `"name"` Name of the animation, as defined in Spine/DragonBones.
* `"speed"` Float, optional speed adjustment for the animations. Default 1.0.
* `"startTime"` String, defines where in the animation to start.
  * `"DEFAULT"` Default, start at the beginning.
  * `"RANDOM"` Start at a random point in the animation.
  * `"EVENLY_SPACED"` Adjusts all relics on the character using the same skeleton to be evenly spaced with each other.
    * Used by Defect's [Orbit](https://github.com/kiooeht/Haberdashery/tree/master/src/main/resources/haberdashery/skeletons/Orbit) animation to keep orbiting relics evenly spaced with each other.

**Examples**:
```json
"animations": [
  "animation1",
  "animation2"
],
```
```json
"animations": [
  {
    "name": "pulse",
    "startTime": "RANDOM"
  },
  "dance",
  {
    "name": "wobble",
    "speed": 3.2
  }
],
```

### OnFlashInfo
Plays an animation when the relic flashes (i.e. when it's `flash()` method is called).
* `"animation"` An [AnimationInfo](#animationinfo).
* `"beforeAction"` Optional, fully qualified class name of an action queued by the relic. Will pause the action queue before this action until the animation is completed or the animation raises an `onFlash continue` [event](Mod-Content#custom-animation-events).

**Examples:**
```json
"onFlash": {
  "animation": "spawnMarbles"
},
```
```json
"onFlash": {
  "animation": "insert",
  "beforeAction": "com.megacrit.cardcrawl.actions.defect.IncreaseMaxOrbAction"
},
```

### OnStance
Defines different animations for a relic to play depending on the stance the player is in.

**Examples:**
```json
"onStance": {
  "Calm": {
	"name": "calm",
	"speed": 0.3,
	"startTime": "RANDOM"
  },
  "Wrath": {
	"name": "wrath",
	"speed": 1.0
  },
  "Divinity": {
	"name": "divinity",
	"speed": 1.8
  }
}
```

### BoneTransform
Allows you to apply extra rotation and scale transformations to specific bones in a relic skeleton. All of the rotation or scale parameters are optional.
* `"name"` Name of the bone in the skeleton to transform.
* `"rotation"` Rotation in degrees to apply to the bone.
* `"scaleX"` Horizontal scale to apply to the bone.
* `"scaleY"` Vertical scale to apply to the bone.

**Examples:**
```json
"boneTransforms": [
  {
	"name": "relic",
	"rotation": -38.0,
	"scaleX": 0.68,
	"scaleY": 0.68
  }
]
```
```json
"boneTransforms": [
  {
	"name": "relic",
	"scaleX": -0.7,
	"scaleY": 0.7
  }
]
```

### VfxInfo
Defines a vfx that an animation can then be spawned by the [vfx custom event](Mod-Content#custom-animation-events). Any ID you use in  vfx event must be the same as an ID defined in this part of your attachment json.
* `"bone"` Name of the bone to spawn the vfx from. The position of the bone will be passed to the constructor of the vfx class as the first and second parameters.
* `"class"` Fully qualified class name of the vfx.
* `"extraArgs"` Map of extra arguments to pass to the vfx constructor. Requires your vfx class be written in Kotlin, as the extra arguments are mapped via named parameters in Kotlin.

**Examples:**

Vfx ID is `marbles`.
```json
"vfx": {
  "marbles": {
	"bone": "marbleSpawn",
	"class": "haberdashery.vfx.BagOfMarblesEffect"
  }
}
```
Vfx ID is `flame`.
```json
"vfx": {
  "flame": {
	"bone": "lightSource",
	"class": "haberdashery.vfx.FlameParticleEffect",
	"extraArgs": {
	  "behind": true
	}
  }
}
```
The extra argument `behind` can be passed into this class.
```kotlin
class FlameParticleEffect(x: Float, y: Float, behind: Boolean = false)
```