# GUI
## Custom Themes
***This is fairly experimental.***
### Steps
You can customize the look and create custom themes fairly easily.
- Simply duplicate one of the demo ones, and name it.
- From here, you can freely change the look of the GUI.

### Theming Layout
The layout displays what parts of the GUI are which, allowing you to easily select parts to customize.

Ensure your theme contains the same frames displayed. However, custom frames can be added, for custom icons or designs.
The "corner" frames below are custom, and don't have to be included.

![image](https://github.com/haiku-balls/rbxVN/assets/65756037/c52d308a-fb32-4769-b496-dd49846b546e)

![image](https://github.com/haiku-balls/rbxVN/assets/65756037/f5ecc044-5d7d-448f-989a-99df603115da)

* "BG": The background image.
* _"CoreBG"_ (Special): Used when transitioning between scenes, or there is no background. 

* "sprite": The character sprite.
* "main": The frame containing the dialogue line and advance symbol.
* "dialogueLine": The actual text line for dialogue.
* "advanceSymbol": The symbol used for the advance indicator. 

* "dialogueSubFrame": The frame containing the subject line.
* "subject": The actual text line for a subject's name.

### Setting it up
After completing your customization, you can now add it to the possible themes in the module.
In the "possibleThemes" array, go and add it.

![image](https://github.com/haiku-balls/rbxVN/assets/65756037/5cd57def-465e-4e22-b325-4e59a6309fa0)

Now simply set it in the configuration menu. Hooray, you have a custom theme!

## Custom assets
This is fairly straightforward. Within the "sysSFX" folder you can change the soundId to whatever you choose.

![image](https://github.com/haiku-balls/rbxVN/assets/65756037/be0ab308-ce13-43b4-8825-0a517cee74c3)

* "sysMenuEnter": the sound effect to play when entering the settings menu.
* "sys_adv": the sound effect to play when advancing text.

BGM, sprites, and voice lines are contained in their respective folders.
