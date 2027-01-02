# METAL GEAR SOLID: Peace Walker

From METAL GEAR SOLID: Peace Walker - Master Collection Version (application `0100C6F01C4F8000`), game version 1.3.1 (v196608), SDK 19. Konami's own engine on NVN.

## Status

Not playable yet. Without `profile/patches.tsv` the game crashed in every run. The patch has not run on a device.

OnePlus 13s, CPH2723 (Snapdragon 8 Elite, Adreno 830, 16GB RAM), Turnip Gen8 V41, 2027-01-02, kit without the patch:

- App 0.2.3: stops in the first second, `AdjustableNetworkSystemClock::Adjust` aborts with Result 0x74. The game needs the clock fix that is in core-0.1.7.
- core-0.1.7: 7 of 7 runs crash at `main+0xf28c` (`RenderThread`, read of `0x20`). Two of them first reached the text prologue of a new game, about 3,400 frames at 30 fps. The other five stopped within seconds.
- `DM_CORE_PREEMPT=lock` (1 run) and the English start options (3 runs) did not stop the crash.

## The loading screen crash

The frame start, `main+0x8c5b0`, signals `RenderThread` at `main+0x8c5d0` and sets the frame's MSAA resolve target only at its end, `main+0x8c73c`. `RenderThread` is on another core and clears that target after each list (`main+0x9dd294`). With a short list it can reach the full-screen effect at `main+0x88434` before the target is set, and resolves into a null target. This comes from reading the code; no trace has caught the order of the two threads.

`patches.tsv` moves the signal to the end of the function: a `nop` at `main+0x8c5d0` and a stub at `main+0x8c740`.

## Which program

The application holds two programs. Program 0 is the collection's Unity launcher. Program 1 (`0100C6F01C4F8001`) is the game, and this kit is for that one.

## Language

The launcher starts the game with `-region` and `-lan`. `main` reads `-lan` as `en`, `fr`, `sp`, `gr`, `it`, `jp` or `pt`, and takes Japanese without it. This kit sets no start options (the app takes `game_args` only from a signed kit), so the game starts in Japanese. All languages but Japanese are in the multilingual add-on `0100C6F01C4F9001`.

## Shaders

104 shaders (52 vertex, 52 pixel) in `SHADER/NX/glslc`. 15 of the 67 files are byte-for-byte copies of others.
