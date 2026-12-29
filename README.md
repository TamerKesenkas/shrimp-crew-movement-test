# My Little Shrimp Crew: prototype

An early version of a game: little shrimps sail a raft, push each other and swim, with up to 4 players on the same home network. For Linux, 64-bit.

## Start

1. Download [movement-test-linux.zip](https://github.com/TamerKesenkas/shrimp-crew-movement-test/raw/main/movement-test-linux.zip) (30 MB) and unzip it.
2. Run `movement-test.x86_64`. If it doesn't start, open a terminal in that folder and run:

   ```sh
   chmod +x movement-test.x86_64
   ./movement-test.x86_64
   ```

You only need to download this once. At start, the program looks here for a newer version and gets it by itself. Keep its two files in one folder.

## Play together

1. Connect all computers to the same home network.
2. One player clicks **Host for friends**.
3. The others wait a few seconds and click **Join the game at ...**.

## Keys

| Key | What it does |
| --- | --- |
| W A S D, mouse, Space | Walk, look, jump |
| E | Take or leave the helm, at the oar at the back |
| At the helm | A / D steer, W / S open and close the sail |
| E next to a coconut half | Pick it up |
| 1 to 4, mouse wheel | Take a slot of the inventory in your claw. The same number again puts it away. With a backpack there are 6 slots |
| C | Open or close crafting |
| Left mouse button | Use what is in your claw: throw a coconut to the +, eat a coconut half, swing a leaf. A swing pushes whoever is in front a little |
| H | Hide or show the help |
| F3 | Show or hide the frames per second (FPS) |
| F10 | Smooth edges: full looks best, fast gives more FPS |
| Space or E in the water | Climb aboard, next to the raft |
| E / Q at a palm tree | Pick a coconut / a leaf |
| V | First or third person |
| F1 / F2 | Narrower / wider field of view |
| Esc | Free the mouse, Esc again opens the menu |

Made with [Godot Engine](https://godotengine.org), see `GODOT-LICENSE.txt`.
