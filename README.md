# Home Is Where You Make It — Early Access

A serious, illustrated survival game about making a home on the road in rural North Carolina. This is an early test build, alone or with friends. It is unfinished, and much of the art is temporary.

![A rider on the farm road](road.jpg)

**[Download](https://github.com/Nookie145/home-is-where-you-make-it-early-access/releases)** · [Pictures and films](https://claude.ai/artifact/2X1QgXkZpG1DBqgnKNoLMu)

| System | Status |
|---|---|
| Linux | 0.1.0, tested on one PC with a Radeon RX 6700 XT |
| Windows | Not available yet |

## What you can do today

- Explore the Jenkins farmhouse, workshop and yard.
- Drive the old school bus while friends move about inside.
- Ride the two dual sport bikes up the trail, open the gates and bring back the red case.
- Take a pistol and a rifle from the crate at the trail barn and deal with the infected.
- Play together in a private game. The host can let players hurt each other, which is off at the start.

## Start on Linux

Download the `.tar.zst` file, then in its folder:

```
tar -xf HomeIsWhereYouMakeIt-0.1.0-linux.tar.zst
cd HomeIsWhereYouMakeIt-0.1.0-linux
./play.sh
```

You need a desktop PC with a modern graphics card, a Vulkan driver and about 3 GB of disk space. If it runs slowly, start it with `SCALE=60 ./play.sh`.

## Play together

1. Everyone installs [Tailscale](https://tailscale.com) and signs in.
2. The host shares their computer with each friend in Tailscale, and the friend accepts.
3. The host starts `./host.sh` and sends friends the address it prints. Send it privately, never in public.
4. Friends start `./join.sh ADDRESS`.

Everyone needs the same version. Join at the start: joining a game that is already under way has not been tested. Neither has this version between two separate PCs.

## Known limits

- Progress is not saved. Every start is a new game.
- Only the guns and the dual sport bikes have sound so far.
- Getting on and off the bike still looks unnatural. New animation is planned.
- The gates on the trail can be ridden around, and the bus cannot climb the trail's hill.
- The first start can stutter while the graphics card prepares its shaders.

All controls, for keyboard and controller, are in `README.txt` in the download.

## Planned, not in the game yet

Turning the bus into a home you customize, a larger world to travel, and saved progress.

---

Free to download and play, see [TERMS.txt](TERMS.txt). This is not an open-source project. [Credits](CREDITS.txt) · [Notices](NOTICES.txt)

Home Is Where You Make It uses the Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.
