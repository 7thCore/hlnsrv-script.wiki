Do yourself a favor and don't install wine from the official distro's repository. Go to the wine wiki and add the repository for your distro. The packages in the distro repositories are out of date. Also install winetricks.

[Wine Wiki - Debian](https://wiki.winehq.org/Debian)

[Wine Wiki - Ubuntu](https://wiki.winehq.org/Ubuntu)

-------------------------

# Debian

Enable 32 bit packages (if you haven't already):

```
sudo dpkg --add-architecture i386
```

Download and add the repository public key to your keyring. Now because apt-key is deprecated we will be using a diffrent command to get the key:

```
wget --quiet -O - https://dl.winehq.org/wine-builds/winehq.key | gpg --dearmor | sudo tee "/usr/share/keyrings/winehq.gpg" >/dev/null
```

Now create a new file at `/etc/apt/sources.list.d/winehq.list` and add the following content:

```
deb [signed-by=/usr/share/keyrings/winehq.gpg] https://dl.winehq.org/wine-builds/debian/ bullseye main
```

Make sure that you have the non-free repository enabled It's needed for SteamCMD.

Check the following file for this line of code (example for Bullseye):

```
cat /etc/apt/sources.list
deb https://deb.debian.org/debian bullseye non-free
```

If it's there and uncommented you're good to go.

Update the packages:

```
sudo apt update
```

-------------------------

# Install winetricks

Download the latest winetricks script, move it to /usr/bin and make it executable:

```
wget  https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
sudo mv winetricks /usr/local/bin/
sudo chmod +x /usr/local/bin/winetricks
```

-------------------------

# Install packages for manual installation

```
sudo apt-get install bash coreutils sudo libpam-systemd grep sed gawk curl rsync wget findutils tmux zip unzip p7zip postfix s-nail cabextract xvfb steamcmd winehq-staging=7.1~bullseye-1 wine-staging=7.1~bullseye-1 wine-staging-amd64=7.1~bullseye-1 wine-staging-i386=7.1~bullseye-1
```

-------------------------
