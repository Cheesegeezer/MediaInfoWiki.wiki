
## Background

The Thumbnail and Chapter images created by emby when using HDR sources and displayed on a SDR screen or a HDR screen before playback begins (*) - look generally colourless and very 'off'.

This extension to the MediaInfo Plugin gives you the option of replacing all the necessary Thumbnails & Chapter points with tonemapped images created from the original HDR source - thus more accurately representing the SDR equivalent image.

(*) HDR TV's will generally only activate their HDR 'Mode' when playback begins - thus the menu's and chapters will be in 'SDR' mode.

Emby have also chosen to change various contrast, gamma and saturation elements in the original images to try and improve it vs raw SDR - but this is no substitute for correctly tonemapping it as you an see from the examples below.

## Examples

Applies to both Chapters and Preview Thumbnails (10 second)

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/bad_HDR_Chapters_and_Thumbs.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/bad_HDR_Chapters_and_Thumbs.PNG)

As you can see above, these chapter points are colourless and dull because they are created from the HDR Source without proper tonemapping.

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/good_HDR_Chapters_and_Thumbs.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/good_HDR_Chapters_and_Thumbs.PNG)

The above images have been passed though the Plugin and are now using HDR > SDR tonemapping.   They are much more vibrant and pleasing to look at.

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/bad3_HDR_Chapters_and_Thumbs.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/bad3_HDR_Chapters_and_Thumbs.PNG)
No tonemapping ..

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/good3_HDR_Chapters_and_Thumbs.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/good3_HDR_Chapters_and_Thumbs.PNG)
With Tonemapping ..

## Requirements / Prerequisites

**Emby FFMpeg**

The emby version of ffmpeg must be used ..



