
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

## Usage / Requirements / Prerequisites

### Emby FFMpeg

The emby version of ffmpeg must be used as this plugin uses a variant of the _quick-image-series_ process which uses a much faster way of grabbing images every 10 seconds to create the thumbnails.    There is no special setup here - the setting/location of ffmpeg is taken from the emby system.

### Temp JPG files

The standard BIF creation process can be very intensive as it creates 100's maybe 1000's of small JPG files to then compile into a BIF file for Emby to use. We are now adding tonemapping into the equation - meaning that the entire process can use a lot of resources on lower powered systems.

The temp jpg files are written to **<emby root location>/programdata/plugins/configurations/BIFTempImages**  We suggest this is a SSD/NVME fast I/O capable location.

### BIFTool

This plugin makes use of the Roku supplied BIFTool - downloaded from here - [Roku BIF Tool](https://developer.roku.com/en-gb/docs/developer-program/media-playback/trick-mode/bif-file-creation.md#!)

It has only been tested on Windows, but the tool appears to be available for - Mac, Linux & Windows

Once downloaded/installed - simply point to biftool.exe in the option below -

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/biftool_save.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/biftool_save.PNG)

### BIF Output

Currently the plugin only saves the tonemapped BIF files when they are stored with the source files.  This option is turned on in the Library settings by toggling the Advanced bar -

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/advanced.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/advanced.PNG)

and then ticking the option to store with the source media -

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/save_location.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/save_location.PNG)

As an example - if my source file was in _c:\media\mymovie.mkv_ - then the associated bif file would now be created in _c:\media\mymovie.bif_

If you already have this option set - then the new bif files will **overwrite** the existing ones.

### Library Selection

You can select to do this on Movies/Films and/or TV Series - but the Item must be HDR - see below -

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/bif_options2.PNG](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/bif_options2.PNG)

### HDR File Types

Any emby Item that is classed as HDR will have it's BIF file tonemapped using the Mobius algorithm.  This was chosen as it creates the brightest and most vivid of images - well suited to Chapter and Thumbnail duties.

The following HDR types are supported -

* HDR10
* HDR10+
* HLG
* Dolby Vision - Profiles 7 & 8

The following HDR types are 'supported' but the output will result in purple or green colour issues.  

* Dolby Vision - Profiles 5

This is simply because Dolby Vision profile 5 has no HDR backwards compatible colour data and thus, no tonemapping algorithm available at time of publishing can correctly tonemap this source.  Emby itself has the same issues - this is not a plugin issue.

### Logging

Extensive Info and Debug logging is available using the **Media Info-HDRConvert** log class.

Example log below -

`2022-06-02 18:23:34.311 Info Media Info-HDRConvert:: HDR Conversion TASK IS STARTING`

`2022-06-02 18:23:34.311 Info Media Info-HDRConvert:: HDR Reprocess Items is ON - Resetting Lists...`

`2022-06-02 18:23:34.311 Info Media Info-HDRConvert:: Resetting HDR Lists for Movies & TV Episodes...`

`2022-06-02 18:23:34.311 Info Media Info-HDRConvert:: Lists for HDR Movies & TV Episodes successfully Reset`
`2022-06-02 18:23:34.311 Info Media Info-HDRConvert:: Getting All Movies in Library`
`2022-06-02 18:23:34.513 Info Media Info-HDRConvert:: **Filtering HDR Movies**`
`2022-06-02 18:23:34.622 Info Media Info-HDRConvert:: Total Movies in Library = 2134`
`2022-06-02 18:23:34.622 Info Media Info-HDRConvert:: Total Movies with HDR to Process = 67`
`2022-06-02 18:23:34.622 Info Media Info-HDRConvert:: Getting All Episodes in Library`
`2022-06-02 18:23:35.711 Info Media Info-HDRConvert:: Filtering HDR Episodes`
`2022-06-02 18:23:37.122 Info Media Info-HDRConvert:: Total Episodes in Library = 31164`
`2022-06-02 18:23:37.122 Info Media Info-HDRConvert:: Total Episodes with HDR to Process = 131`
`2022-06-02 18:23:37.122 Info Media Info-HDRConvert:: Total HDR Items to process = 198`
`2022-06-02 18:27:50.904 Info Media Info-HDRConvert:: Movie to extract HDR = Léon: The Professional `
`2022-06-02 18:32:37.530 Debug Media Info-HDRConvert:: Image Extraction was Successful for Léon: The Professional and took 286 seconds`
`2022-06-02 18:32:37.530 Debug Media Info-HDRConvert:: Creating Bif File`
`2022-06-02 18:32:37.530 Debug Media Info-HDRConvert:: BifTool Path =C:\bif\biftool.exe`
`2022-06-02 18:32:37.625 Debug Media Info-HDRConvert:: Bif File Successfully Created for Léon: The Professional and took 95milliseconds`
`2022-06-02 18:32:37.627 Debug Media Info-HDRConvert:: File exists..... Replacing BIF File in \\media\Films 4K\Léon The Professional (1994) [tmdbid=101]`
`2022-06-02 18:32:37.684 Info Media Info-HDRConvert:: HDR-SDR Conversion completed for Léon: The Professional `





