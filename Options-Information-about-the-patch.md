Options: Information about the patch
==
### [YouTube](https://github.com/inotia00/revanced-patches/tree/revanced-extended#-comgoogleandroidyoutube)

### [YouTube Music](https://github.com/inotia00/revanced-patches/tree/revanced-extended#-comgoogleandroidappsyoutubemusic)

Patches that need to be included or excluded depending on the situation
==

### If you want the ROOT version:
- Don't Select MicroG Support

Using CLI: `-e "MicroG support"`

### If you wants Custom App Icon:
- Don't Select Custom Branding Icon YouTube / Custom Branding Icon YouTube Music

Using CLI: `-i "Custom branding icon YouTube"` `-i "Custom branding icon YouTube Music"`

※ You can change the app icon directly by opening `options.json` in an editor. (Available values: `MMT`, `Revancify Blue`, `Revancify Red`, and you can also enter the absolute path where the icon file exists.)

### If you wants Original App Icon:
- Don't Select Custom Branding Icon YouTube / Custom Branding Icon YouTube Music

Using CLI: `-e "Custom branding icon YouTube"` `-e "Custom branding icon YouTube Music"`

### If you wants Custom App Name:
- Select Custom Branding Name YouTube / Custom Branding Name YouTube Music

Using CLI: `-i "Custom branding name YouTube"` `-i "Custom branding name YouTube Music"`

※ You can change the app name directly by opening `options.json` in an editor. (Default: ReVanced Extended)

### If you wants Original App Name:
- Don't Select Custom Branding Name YouTube / Custom Branding Name YouTube Music

Using CLI: `-e "Custom branding name YouTube"` `-e "Custom branding name YouTube Music"`

### If you wants Stock YouTube Theme:
- Don't Select Theme
- Don't Select Materialyou

Using CLI: `-e "Theme" -e "MaterialYou"`


### If you wants Only Black Theme:
- Select Theme
- Don't Select Materialyou

Using CLI: `-i "Theme" -e "MaterialYou"`

### If you wants MaterialYou Theme (Only for Android 12+):
(Material Light Theme + Material Dark Theme)
- Don't Select Theme
- Select Materialyou

Using CLI: `-e "Theme" -i "MaterialYou"`

### If you wants MaterialYou Theme (Only for Android 12+) + Black Theme:
(Material Light Theme + Amoled Dark Theme)
- Select Theme
- Select Materialyou

Using CLI: `-i "Theme" -i "MaterialYou"`
