Options: Information about the patch
==
### [YouTube](https://github.com/inotia00/revanced-patches/tree/revanced-extended#-comgoogleandroidyoutube)

### [YouTube Music](https://github.com/inotia00/revanced-patches/tree/revanced-extended#-comgoogleandroidappsyoutubemusic)

Patches that need to be included or excluded depending on the situation
==

### If you want the ROOT version:
- Don't Select MicroG Support

Using CLI: `-e "MicroG support"`

### If you want a Revancify Red Icon:
- Don't Select Custom Branding Icon MMT
- Select Custom Branding Icon Revancify Red
- Don't Select Custom Branding Icon Revancify Blue

Using CLI: `-e "Custom branding icon MMT" -i "Custom branding icon Revancify Red" -e "Custom branding icon Revancify Blue"`

### If you want a Revancify Blue Icon:
- Don't Select Custom Branding Icon MMT
- Don't Select Custom Branding Icon Revancify Red
- Select Custom Branding Icon Revancify Blue

Using CLI: `-e "Custom branding icon MMT" -e "Custom branding icon Revancify Red" -i "Custom branding icon Revancify Blue"`

### If you want a MMT Icon:
- Select Custom Branding Icon MMT
- Don't Select Custom Branding Icon Revancify Red
- Don't Select Custom Branding Icon Revancify Blue

Using CLI: `-i "Custom branding icon MMT" -e "Custom branding icon Revancify Red" -e "Custom branding icon Revancify Blue"`

### If you want the Original YouTube Icon:
- Don't Select Custom Branding Icon MMT
- Don't Select Custom Branding Icon Revancify Red
- Don't Select Custom Branding Icon Revancify Blue

Using CLI: `-e "Custom branding icon MMT" -e "Custom branding icon Revancify Red" -e "Custom branding icon Revancify Blue"`

### If you want a Custom App Name:
- Select Custom Branding Name YouTube / Custom Branding Name YouTube Music

Using CLI: `-i "Custom branding name YouTube"` `-i "Custom branding name YouTube Music"`

※ You can change the app name directly by opening `options.json` in an editor. (Default: ReVanced Extended)

### If you want the Original App Name:
- Don't Select Custom Branding Name YouTube / Custom Branding Name YouTube Music

Using CLI: `-e "Custom branding name YouTube"` `-e "Custom branding name YouTube Music"`

### If you want Stock YouTube Theme:
- Don't Select Theme
- Don't Select Materialyou

Using CLI: `-e "Theme" -e "MaterialYou"`


### If you want Only Black Theme:
- Select Theme
- Don't Select Materialyou

Using CLI: `-i "Theme" -e "MaterialYou"`

### If you want MaterialYou Theme (Only for Android 12+):
(Material Light Theme + Material Dark Theme)
- Don't Select Theme
- Select Materialyou

Using CLI: `-e "Theme" -i "MaterialYou"`

### If you want MaterialYou Theme (Only for Android 12+) + Black Theme:
(Material Light Theme + Amoled Dark Theme)
- Select Theme
- Select Materialyou

Using CLI: `-i "Theme" -i "MaterialYou"`
