## Installation helpers for installing the packages on various OS systems
### Linux - Windows - MAC - NAS Servers

## 1. Windows

* [MediaInfo - Windows (use CLI Versions!)](https://mediaarea.net/en/MediaInfo/Download/Windows)
* [MKVtoolnix (containing mkvpropedit) - Windows Download Area ](https://mkvtoolnix.download/downloads.html#windows)

## 2. Synology NAS
__Courtesy of Frostbyte__

Here's the repository, which you will need to add to Package Center in order to get the MediaInfo and MKVToolNix packages.  Then just click on Community and install as normal.

**[SynoCommunity](https://packages.synocommunity.com/)**

![image](https://user-images.githubusercontent.com/5146466/171997841-3682e6a5-1f74-46c8-aaa5-19ca1f4a7c98.png)

## 3. MAC

* [MediaInfo - Mac (use CLI versions!)](https://mediaarea.net/en/MediaInfo/Download/Mac_OS)
* [MKVtoolnix (containing mkvpropedit) - Mac Download Area ](https://mkvtoolnix.download/downloads.html#macosx)

## 4. Linux

There may be some issues with the emby libstdc++ library that MediaInfo has a dependency on.  If there are, then please refer to [this](https://emby.media/community/index.php?/topic/108984-mediainfo-for-emby-pluginhdr-vision-atmos-dtsx/&do=findComment&comment=1159179) post in the emby forums to re-point mediainfo to use the external (newer) library.

* [MediaInfo - Various Linux Repositories are available - use CLI versions!](https://mediaarea.net/en/MediaInfo/Download)
* [MKVtoolnix (containing mkvpropedit) - Download Area ](https://mkvtoolnix.download/downloads.html)

## 5. Docker

As this plugin requires third party executables that are not part of the Official Emby Docker build - this unfortunately means that it is not currently possible to use this Plugin if using Docker.

