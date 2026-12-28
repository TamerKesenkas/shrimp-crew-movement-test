# Shrimp Crew movement test

A small test program: walk, jump and steer on a moving raft with up to 4 players on the same home network. For Linux, 64-bit.

## Start

1. Download [movement-test-3-linux.zip](https://github.com/TamerKesenkas/shrimp-crew-movement-test/raw/main/movement-test-3-linux.zip) (30 MB) and unzip it.
2. Run `movement-test.x86_64`. If it doesn't start, open a terminal in that folder and run:

   ```sh
   chmod +x movement-test.x86_64
   ./movement-test.x86_64
   ```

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
| V | First person or behind you |
| Esc | Free the mouse, Esc again opens the menu |

Made with [Godot Engine](https://godotengine.org), see `GODOT-LICENSE.txt`.
