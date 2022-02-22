# Install the package from the repository

A repository is available for Arch and Debian based distributions. If you wish to recieve script updates along with your system updates you can add the repository to your package manager.

Instructions are available [here.](https://github.com/7thCore/pkg-repo)

-------------------------

# Install the package manually

Download the package from the repository and install it:

Arch users will have to install steamcmd from the aur before attempting to install the package.

- Arch based distro:

```
sudo pacman -U /path/to/hlnsrv-script-1.0-1-x86_64.pkg.tar.zst
```

- Debian based distro:

```
sudo apt install /path/to/hlnsrv-server_1.0-1_amd64.deb
```

All the required packages are listed as dependacies in the script package and they will be installed automaticaly

-------------------------

# User login and script configuration

```
sudo -i -u hlnsrv
hlnsrv-script config_script
```

-------------------------
