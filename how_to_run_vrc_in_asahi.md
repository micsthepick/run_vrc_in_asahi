# how to run vrchat on asahi linux


## prerequisites:

up to date Asahi Fedora remix install, with steam installed

## steps

1. download VRChat from steam

2. Install proton-ge-rtsp
make a new compatibilitytools.d dir at `mkdir -p ~/.steam/steam/compatibilitytools.d`
download (proton-ge-rtsp)[https://github.com/SpookySkeletons/proton-ge-rtsp], and extract contents to that dir.
(`tar -xvf GE-Proton*.tar.gz -C ~/.steam/steam/compatibilitytools.d/`)
set the compatibility tool for VRChat to proton-ge-rtsp and run once

3. Install winetricks and protontricks

install winetricks manually since wine-common is a dependency in fedora and not available for aarch64
```
curl -LO https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
chmod +x winetricks
sudo mv winetricks /usr/local/bin/
```
protontricks may be installed with pip:
```
pip3 install protontricks
```

4. install vcrun2019 with winetricks and protontricks, will need to remove broken symlinks from the pfx first

```
find ~/.steam/steam/steamapps/compatdata/438100/pfx/drive_c/windows \
  -type l \
  ! -exec test -e {} \; \
  -delete

PROTON="$HOME/.local/share/Steam/compatibilitytools.d/GE-Proton10-33-rtsp23-4"
cd $HOME/.local/share/Steam/steamapps/common/VRChat
muvm --emu=fex --tty --interactive \
  -e SteamAppId=438100 \
  -e STEAM_COMPAT_APP_ID=438100 \
  -e STEAM_COMPAT_DATA_PATH=$HOME/.steam/steam/steamapps/compatdata/438100 \
  -e STEAM_COMPAT_CLIENT_INSTALL_PATH=$HOME/.local/share/Steam \
  -e WINEPREFIX=$HOME/.steam/steam/steamapps/compatdata/438100/pfx \
  protontricks 438100 vcrun2019
```

5. Run VRChat:
unfortunately at this time EAC doesn't seem to be cooperating with muvm, or there's some odd issue like that, but you can still launch in offline mode:
```
PROTON="$HOME/.local/share/Steam/compatibilitytools.d/GE-Proton10-33-rtsp23-4"
cd $HOME/.local/share/Steam/steamapps/common/VRChat
muvm --emu=fex --tty --interactive \
  -e SteamAppId=438100 \
  -e STEAM_COMPAT_APP_ID=438100 \
  -e STEAM_COMPAT_DATA_PATH=$HOME/.steam/steam/steamapps/compatdata/438100 \
  -e STEAM_COMPAT_CLIENT_INSTALL_PATH=$HOME/.local/share/Steam \
  -e WINEPREFIX=$HOME/.steam/steam/steamapps/compatdata/438100/pfx \
  protontricks-launch --appid 438100 $HOME/.local/share/Steam/steamapps/common/VRChat/VRChat.exe
```
