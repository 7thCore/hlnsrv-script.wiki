# First time configuration

There's really not much to do with the first configuration of the script appart from a simple login and command execution

# User login and script configuration

Login to the hlnsrv user, run the script and follow the instructions:

```
hlnsrv-script config_script
```

# Manual configuration

These are the default values for the script configuration:

```
/srv/hlnsrv/config/hlnsrv-script.conf
```
```
script_tmpfs=0
script_commands=0
script_bckp_delold=7
script_log_delold=7
script_log_game_delold=7
script_dump_game_delold=7
script_timeout_save=120
```

-------------------------

# Wine prefix generation

To generate the wine prefix execute the following commands:

```
Xvfb :5 -screen 0 1024x768x16 &
env WINEARCH=win64 WINEDEBUG=-all WINEDLLOVERRIDES="mscoree=d" WINEPREFIX=/srv/hlnsrv/server wineboot --init /nogui
env WINEARCH=win64 WINEDEBUG=-all WINEPREFIX=/srv/hlnsrv/server winetricks corefonts
env DISPLAY=:5.0 WINEARCH=win64 WINEDEBUG=-all WINEPREFIX=/srv/hlnsrv/server winetricks -q vcrun2015
env WINEARCH=win64 WINEDEBUG=-all WINEPREFIX=/srv/hlnsrv/server winetricks -q --force dotnet48
env WINEARCH=win64 WINEDEBUG=-all WINEPREFIX=/srv/hlnsrv/server winetricks sound=disabled
pkill -f Xvfb
```

-------------------------
