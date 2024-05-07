As Infinity Plus makes use of Packwiz, creating and updating an Infinity Plus server is simple.

## Standard Install

- Use the [Fabric Installer](https://fabricmc.net/use/installer/) to create a basic Fabric server in the directory of your choice.
    - Minecraft Version: 1.20.1
    - Fabric Version: 0.15.10 (highest should work)
- Download [Packwiz Installer](https://github.com/packwiz/packwiz-installer/releases/download/v0.5.14/packwiz-installer.jar) and [Packwiz Bootstrapper](https://github.com/packwiz/packwiz-installer-bootstrap/releases/download/v0.0.3/packwiz-installer-bootstrap.jar) to your server's directory.
- Run the command `java -jar packwiz-installer-bootstrap.jar -g -s server https://asphodel.cc/packwiz/Modrinth/Infinity-Plus/pack.toml` to automatically download all the server mods.
- You can then start the server normally. You can either re-run the `java -jar packwiz-installer-bootstrap.jar -g -s server https://asphodel.cc/packwiz/Modrinth/Infinity-Plus/pack.toml` command to update your pack manually, or add it to your start script below.


## Linux Start Script
You can add the packwiz command to your start script to automatically update the server whenever it restarts.
```bash
#!/usr/bin/env bash
java -jar packwiz-installer-bootstrap.jar -g -s server https://asphodel.cc/packwiz/Modrinth/Infinity-Plus/pack.toml
java -Xmx2G -jar fabric-server-launch.jar nogui
```
## Windows Start Script
You can add the packwiz command to your start script to automatically update the server whenever it restarts.
```powershell
java -jar packwiz-installer-bootstrap.jar -g -s server https://asphodel.cc/packwiz/Modrinth/Infinity-Plus/pack.toml
java -Xmx2G -jar fabric-server-launch.jar nogui
pause
```

## Alternate Install Methods
- [Crafty Controller](https://craftycontrol.com) can generate a Fabric server automatically. Create a Fabric server using their tools, then add Packwiz's files as directed above using `wget`. Note that you'll need to do this in the terminal signed in as the Crafty user to prevent file permission issues. You'll need to run the `java -jar packwiz-installer-bootstrap.jar -g -s server https://asphodel.cc/packwiz/Modrinth/Infinity-Plus/pack.toml` command as the Crafty user manually, as Crafty does not seem to support running multiple commands to start the server.
    - If you use Crafty and don't want to install via Packwiz, Crafty's documentation has a [guide on installing the .mrpack version](https://docs.craftycontrol.com/pages/user-guide/faq/#setting-up-modrinth-modpacks-with-crafty) that works with the Modrinth version of Infinity Plus.
- itzg's [docker-minecraft-server](https://github.com/itzg/docker-minecraft-server) has built in support for packwiz. You can set the PACKWIZ_URL to be `https://asphodel.cc/packwiz/Modrinth/Infinity-Plus/pack.toml`, and the container will bootstrap packwiz-installer and install/update the provided pack. See [the documentation](https://docker-minecraft-server.readthedocs.io/en/latest/mods-and-plugins/packwiz/) for more information.