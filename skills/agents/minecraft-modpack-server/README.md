# minecraft-modpack-server

Sets up a modded Minecraft server (NeoForge or Forge) from a CurseForge or Modrinth server pack zip: Java, mod loader install, `server.properties`, JVM tuning, firewall, launch script and world backups. Reach for it when you want to host a modpack for friends on a Linux or macOS machine.

## Example prompts

- "Set up an All the Mods 10 server on this Ubuntu box from this server pack zip: <URL>. Four players, whitelist only, hourly backups."
- "My NeoForge server logs 'Can't keep up!' with 6 players and 300 mods on a 32 GB machine. Tune the JVM args and view distance."
- "Add an automated world backup to the Forge server in ~/minecraft-server that keeps the last 24 archives."

## Example output

The skill first asks for preferences (MOTD, seed, difficulty, online mode, player count, RAM, whitelist, backups), then works through the setup:

```text
Pack inspected: NeoForge 21.1.x, Minecraft 1.21.1, ~450 mods, needs Java 21.

$ sudo apt install openjdk-21-jre-headless
$ cd ~/minecraft-server/server && ATM10_INSTALL_ONLY=true bash startserver.sh
$ echo "eula=true" > ~/minecraft-server/server/eula.txt

server.properties
  motd=ATM10 | Friends
  online-mode=true
  white-list=true
  difficulty=hard
  allow-flight=true          # required for modded, jetpacks get players kicked otherwise
  max-tick-time=180000
  view-distance=10
  simulation-distance=6

user_jvm_args.txt
  -Xms12G -Xmx24G -XX:+UseG1GC -XX:MaxGCPauseMillis=200 ...

$ sudo ufw allow 25565/tcp comment "Minecraft Server"
$ ~/start-minecraft.sh            # clean launch script, no auto-restart loop
$ crontab -l | grep backup.sh
0 * * * * /home/mc/minecraft-server/backup.sh >> .../backups/backup.log 2>&1

Verify: tail -f ~/minecraft-server/server/logs/latest.log and wait for "Done (Xs)!".
First start takes several minutes for a pack this size.
```

*Illustrative sample, not a recorded run.*
