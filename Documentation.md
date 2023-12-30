# Visual Novel Documentation

## Configuration
Within the module there is a configuration folder with values.
### bgmFade
**_Experimental_** -- _When enabled this mimics the "fade" feature in Visual Novels like Rewrite._  
When a voice line is active, the BGM will fade to a lower volume; after some time the BGM will fade back to normal volume.

### theme
**_Experimental_** -- A string of the theme you want to use. Possible themes are listed [here](https://github.com/haiku-balls/roblox_visualNovel/wiki/Themes).

## Functions
### Say Dialogue (Line; w/ Voice Line Support)
```lua
vnEngine.sayDialogue(subject: string, text: string, color: string, voiceName: string, soundFX: string)
```
### Arguments
- subject (string; optional): _The name of the person speaking. Set this to "nil" to omit it. Commonly in VNs this is the main character's inner voice._
- text (string; required): _The text to say._
- color (string; optional): _The hex code (#00000) of the color you want to set the text as._
- voiceName (string; optional): _The name of the voice line you want to play. (Name of the instance in explorer)_
- soundFX (unused; experimental)

### Example Usage
```lua
vnEngine.sayDialogue("Kotarou", [["Sorry, but I'm not really into card games..."]], "#ffce53")
```

***

### BGM
```lua
vnEngine.BGM(bgmName: string, fadeOut: boolean, fadeIn: boolean, fadeDuration: number)

```
### Arguments
- bgmName (string; required): _The name of the BGM to play. (Name of the instance in explorer)_
- fadeOut (boolean; optional): _Whether or not to fade out the current BGM._
- fadeIn (boolean; optional): _Whether or not to fade in this BGM after it starts playing._
- fadeDuration (boolean; required IF fade is enabled): _How long (in seconds) should the fading take place for._

### Example Usage
```lua
vnEngine.BGM("dis_pain")
```

***

### Audio Clip (SFX)
```lua
vnEngine.playAudioClip(audioClip)
```
### Arguments
- audioClip (string; required): _The name of the SFX to play. (Name of the instance in explorer)_