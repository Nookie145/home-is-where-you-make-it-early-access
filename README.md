# Home Is Where You Make It — Early Access

A serious, illustrated survival game about making a home on the road in rural North Carolina. This is an early test build, alone or with friends. It is unfinished, and much of the art is temporary.

![A rider on the farm road](road.jpg)

**[Download](https://github.com/Nookie145/home-is-where-you-make-it-early-access/releases)** · [Pictures and films](https://claude.ai/artifact/2X1QgXkZpG1DBqgnKNoLMu)

| System | Status |
|---|---|
| Linux | 0.2.1, tested on one PC with a Radeon RX 6700 XT, and hosted a Windows guest over Tailscale |
| Windows | 0.2.1, opened on Windows 11 with a GeForce RTX 5070 Ti, and joined a Linux host over Tailscale |

## What you can do today

- Explore the Jenkins farmhouse, workshop and yard.
- Drive the old school bus while friends move about inside.
- Ride the two dual sport bikes up the trail, open the gates and bring back the red case.
- Take a pistol and a rifle from the crate at the trail barn and deal with the infected.
- Live through rain, clear spells, dusk and very dark nights. A day lasts 24 real minutes, and everybody in a game has the same weather and the same hour.
- Find gun parts and fit them. Each one changes how the gun handles.
- Look after yourself: wounds bleed, hurt arms and legs slow you down, and you get hungry. Food and medical kits are in the farmhouse and the barn, and a kit helps up a teammate who is down.
- Play together in a private game. The host can let players hurt each other, which is off at the start.

## Start on Windows

Download the `.zip`, unpack it and open `play.bat`. Windows may warn that the publisher is unknown, because the game is not signed.

## Start on Linux

Download the `.tar.zst` file, then in its folder:

```
tar -xf HomeIsWhereYouMakeIt-0.2.1-linux.tar.zst
cd HomeIsWhereYouMakeIt-0.2.1-linux
./play.sh
```

You need a desktop PC with a modern graphics card, a Vulkan driver and about 3 GB of disk space. If it runs slowly, start it with `SCALE=60 ./play.sh`.

## Play together

1. Everyone installs [Tailscale](https://tailscale.com) and signs in.
2. The host shares their computer with each friend in Tailscale, and the friend accepts.
3. The host starts `host.bat` on Windows or `./host.sh` on Linux.
4. Friends open `join.bat` on Windows or `./join.sh` on Linux. It finds the host by itself on your Tailscale network, and waits if nobody is hosting yet. If two friends host at once, pass the host's Tailscale address (`./join.sh ADDRESS` or `join.bat ADDRESS`).

Everyone needs the same version: 0.2.0 and 0.2.1 cannot play together. Friends can join a game that is already under way. A Windows PC has joined a Linux host this way. Joining without an address on Windows and hosting on Windows have not been tested yet.

## Known limits

- Progress is not saved. Every start is a new game, with new weather.
- There is no flashlight yet, and a rainy night is very dark.
- Rain and storms make the game run slower.
- Damage, healing, hunger and weather numbers are first tries and will change.
- Much is still silent: rain, thunder and the school bus have no sound yet.
- The gates on the trail can be ridden around, and the bus cannot climb the trail's hill.
- The first start can stutter while the graphics card prepares its shaders.

All controls, for keyboard and controller, are in `README.txt` in the download.

## Planned, not in the game yet

Turning the bus into a home you customize, a larger world to travel, and saved progress.

---

Free to download and play, see [TERMS.txt](TERMS.txt). This is not an open-source project. [Credits](CREDITS.txt) · [Notices](NOTICES.txt)

Home Is Where You Make It uses the Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.
