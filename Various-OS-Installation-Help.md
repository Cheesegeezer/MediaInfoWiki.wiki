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

**CAUTION - DSM v7.2 is NOT compatible with the Synocommunity verions.   If using DSM 7.2 - you will need to source the external applications yourself (mediainfocli and mkvpropedit) and then re-point the Plugin to the new versions once updated.   We cannot provide direct support for this unfortunately, but once uploaded, the Plugin should work again. **

### File paths in Plugin - (thanks @Teddyknuddel)

![https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/synology_appstore.jpg](https://github.com/Cheesegeezer/MediaInfoWiki/blob/main/synology_appstore.jpg)

## 3. MAC

* [MediaInfo - Mac (use CLI versions!)](https://mediaarea.net/en/MediaInfo/Download/Mac_OS)
* [MKVtoolnix (containing mkvpropedit) - Mac Download Area ](https://mkvtoolnix.download/downloads.html#macosx)

## 4. Linux

There may be some issues with the emby libstdc++ library that MediaInfo has a dependency on.  If there are, then please refer to [this](https://emby.media/community/index.php?/topic/108984-mediainfo-for-emby-pluginhdr-vision-atmos-dtsx/&do=findComment&comment=1159179) post in the emby forums to re-point mediainfo to use the external (newer) library.

* [MediaInfo - Various Linux Repositories are available - use CLI versions!](https://mediaarea.net/en/MediaInfo/Download)
* [MKVtoolnix (containing mkvpropedit) - Download Area ](https://mkvtoolnix.download/downloads.html)

## 5. Docker

Many thanks to @MrLinford from the emby forums for providing the instructions below. 

Link to the page here - [Link](https://emby.media/community/index.php?/topic/108984-mediainfo-for-emby-pluginhdr-vision-atmos-dtsx/&do=findComment&comment=1199485)

**First you need to connect to the emby containter:**

`docker exec -it <container> bash`

---

**Install mediainfo (https://mediaarea.net/en/MediaInfo/Download/Ubuntu):**

`apt-get install mediainfo`

---

**Install mkvtoolnix (https://mkvtoolnix.download/downloads.html#ubuntu):**

`curl -o /usr/share/keyrings/gpg-pub-moritzbunkus.gpg https://mkvtoolnix.download/gpg-pub-moritzbunkus.gpg`

`cd /etc/apt/sources.list.d`

`touch mkvtoolnix.download.list`

`cat > mkvtoolnix.download.list`

**Paste the below the Crtl+D to exit:**

    deb [signed-by=/usr/share/keyrings/gpg-pub-moritzbunkus.gpg] https://mkvtoolnix.download/ubuntu/ jammy main
    deb-src [signed-by=/usr/share/keyrings/gpg-pub-moritzbunkus.gpg] https://mkvtoolnix.download/ubuntu/ jammy main

Now simply run `apt update` followed by `apt install mkvtoolnix=70.0.0-0~ubuntu2204bunkus01 mkvtoolnix-gui=70.0.0-0~ubuntu2204bunkus01`

---

**Download BifTool Executables:**

`curl -Lo /tmp/biftool_linux.zip https://github.com/rokudev/samples/raw/master/utilities/bif%20tool/biftool_linux.zip`

**Installed unzip:**

`apt-get install unzip`


**Extract BifTool zip file to /bin/:**

`unzip /tmp/biftool_linux.zip -d /bin`

---

Configure the Media Toolbox plugin, applications installed will be located in `/bin/`

## 6. Nvidia Shield (Server)

Unfortunately it is not possible to run this Plugin when using the Nvidia Shield as an Emby server, as while MediaInfo itself is available via the Google Play Store, the MKVTOOLNIX utilities containing the required MKVPROPEDIT is not.

