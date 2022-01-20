# Download the script and install it
Log in to your server with ssh and execute:

```
git clone https://github.com/7thCore/hlnsrv-script
```

Copy the two hlnsrv scripts to /usr/bin

```
cp ./hlnsrv-script.bash /usr/bin/hlnsrv-script
cp ./hlnsrv-commands.bash /usr/bin/hlnsrv-commands
```

# User and folder structure creation

Create the hlnsrv user

```
useradd --system -g hlnsrv -d /srv/hlnsrv/ -s /bin/bash hlnsrv
```

Create the folder structure for the server:

```
mkdir -p /srv/hlnsrv/{server,config,updates,backups,logs,tmpfs}
mkdir -p /srv/hlnsrv/.config/systemd/user
```

# Service and timer installation

Copy all the .service and .timer files to the user directory

```
cp ./*.service /srv/hlnsrv/.config/systemd/user/
cp ./*.timer /srv/hlnsrv/.config/systemd/user/
```

# Bash profile installation and permissions configuration

Copy the bash profile to the hlnsrv directory

```
cp ./bash_profile /srv/hlnsrv/.bash_profile
```

Give file permissions to the user

```
chown -R hlnsrv:hlnsrv /srv/hlnsrv
```

# Configure user service

Start the user service and enable linger

```
loginctl enable-linger hlnsrv
systemctl start user@$(id -u hlnsrv).service
```

# User login and script configuration

```
sudo -i -u hlnsrv
hlnsrv-script config_script
```

-------------------------
