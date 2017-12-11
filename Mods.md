In addition to the theme itself there are several smaller and larger mods available for ClearVision.

---
### List of mods
| Name | Author | Description | CSS Link |
|---|---|---|---|
| Contrast Improvements | [Hebgbs](https://github.com/Hebgbs) | Black text and objects where it is otherwise difficult to see with brighter colours | [ContrastImprovements.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/ContrastImprovements.css) |
| Eclipsing Avatars | [Hebgbs](https://github.com/Hebgbs) | User status enhancer to make avatars fit in with a lunar-style theme | [EclipsingAvatars.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/EclipsingAvatars.css) |
| Clean Status Picker | [Zerthox](https://github.com/Zerthox) | Remove unnecessary help texts from status picker | [CleanStatusPicker.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/CleanStatusPicker.css) |
| Lightify | [Zerthox](https://github.com/Zerthox) | Make light version really light<br> (Reverts back to old version) | [Lightify.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/Lightify.css) |
| No Loading Animations | [Zerthox](https://github.com/Zerthox) | Remove ClearVision start up animations | [NoLoadingAnimations.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/NoLoadingAnimations.css) |
| No Nitro Marks | [Zerthox](https://github.com/Zerthox) | Remove ClearVision Nitro user marks | [NoNitroMarks.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/NoNitroMarks.css) |
| Ombre Background | [Hebgbs](https://github.com/Hebgbs) |  A style for people who want to embrace their inner fashionista; This will supersede the dark tint in ClearVision with a gradient of your choosing. | [OmbreBackground.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/OmbreBackground.css) |
| Remove Shadows | [Zerthox](https://github.com/Zerthox) | Remove Shadows behind avatars & guilds | [RemoveShadows.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/RemoveShadows.css) |
| Smooth Backgrounds | [Zerthox](https://github.com/Zerthox) & [Hebgbs](https://github.com/Hebgbs) | Make the background really clear & more smooth | [SmoothBackgrounds.css](https://gitcdn.xyz/cdn/Zerthox/ClearVision/master/mods/SmoothBackgrounds.css) |

---

### Submitting mods
If you want to *submit new mods*, join the ClearVision Discord server and message an Admin.    
After the Admins has looked over your CSS and approved the mod, it will be uploaded to the mod folder, added to the wiki and you will recieve the `CSS Dev` role.

**ClearVision Discord server: [Click to join!](https://discord.gg/HmVKer8)**

---

### Downloading mods
1. Open your theme folder *(If you dont know how, you can find it on the [Installation wiki page](Installation#3-installing-the-theme))*
2. Open the ClearVision theme file
3. Find the line that looks like this:
```css
@import url(https://gitcdn.xyz/repo/Zerthox/ClearVision/master/css/ClearVision_v5.min.css);
```
4. Paste the following after it: `@import url();`
5. Copy the link to the mods CSS
6. Paste the link between the two brackets  
Now it should look like this (In this example the mod name is replaced with `[...]`):
```css
@import url(https://gitcdn.xyz/repo/Zerthox/ClearVision/master/css/ClearVision_v5.min.css);
@import url(https://gitcdn.xyz/repo/Zerthox/ClearVision/master/mods/[...].css);
```
7. Save the file and reload Discord

---