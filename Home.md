Welcome to the Haberdashery wiki. This wiki covers how to use Haberdashery to create new relic attachments for characters, whether you want to
* Add base game relics to base game characters that Haberdashery doesn't already have.
* Add modded relics to base game characters.
* Add relics to modded characters[<sup>1</sup>](#1-note-about-modded-characters).

the process is the same.
1. Be in a run as the character you want to add relics to.
1. Open the BaseMod console and enter the [console command](Console-Commands) `haberdashery add <relicID>`.
![java_W0YHlKaqm8](https://github.com/user-attachments/assets/c5824c4d-1332-4c31-b16a-1b2494fcafbf)
1. A bunch of dots and lines will appear over the character model, these represent the bones of the character's animation skeleton. The green dots are the start point of the bone, the red lines are the direction and length of the bone, generally pointing towards the next bone (i.e. a bone starts at the shoulder and points towards the elbow, then another bone starts at the elbow and points towards the wrist). Click on the green dot for the bone you want the relic to be attached to. There will be an info panel on the left that tells you the name of the bone you are hovering over to help you select the bone you want. As covered on the [Editor Controls](Editor-Controls) page, you can press P to toggle pausing the player animation to help with selecting moving bones.
![java_heFIq0HTvE](https://github.com/user-attachments/assets/eeda6645-2e8e-48f3-81e0-6aa6e99f9e45)
1. At this point you will be put into the Attachment Editor and can begin customizing the exact placement of the relic using the [Editor Controls](Editor-Controls).
![java_Y1TgyUilx2](https://github.com/user-attachments/assets/fb8c9489-b753-4406-8a34-7590dd23b127)
1. Once you're done with the editor, be sure to press F to save your new attachment to file. It will be saved to a `.json` file in the `haberdashery` directory inside your Slay the Spire install directory. The file will be named the same as the character's PlayerClass enum name lowercase.
    1. If you need some of the more complex attachment features that the editor doesn't cover (such as animated relics), you will need to manually edit the attachment in its json file. See [Attachment Files](Attachment-Files) for more detailed information about what can be accomplished with manual json editing.
1. Finally, move any attachment json files and [masks](Editor-Controls#mask-edit-controls) into the haberdashery directory as per [Mod Content](Mod-Content). As the editor generates files in the local haberdashery directory in the correct structure, it is usually best to just move all the files in it to your mod's haberdashery directory as is.

#### 1. Note About Modded Characters
Haberdashery only supports characters that use Spine animations, NOT [Spriter](https://github.com/daviscook477/BaseMod/wiki/Custom-Character-Animations#spriter-animations) animations.