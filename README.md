# My Little Shrimp Crew

An early version of a game: little shrimps start with nothing on an island, collect and craft, sail a raft, push each other and swim, with up to 4 players, at home or over the internet. For Windows and Linux, 64-bit.

## Start on Windows

1. Download [My-Little-Shrimp-Crew-0.7.29-windows.zip](https://github.com/TamerKesenkas/shrimp-crew-movement-test/raw/main/My-Little-Shrimp-Crew-0.7.29-windows.zip) (53 MB).
2. Right-click the zip and choose **Extract All**. Don't start the game from inside the zip.
3. Open the folder `My-Little-Shrimp-Crew` and start `My-Little-Shrimp-Crew.exe`.

Windows may say "Windows protected your PC", because the program isn't signed. Click **More info**, then **Run anyway**. If Windows asks about the network, allow it for private networks, so that friends at home find each other.

## Start on Linux

1. Download [My-Little-Shrimp-Crew-0.7.4-linux.zip](https://github.com/TamerKesenkas/shrimp-crew-movement-test/raw/main/My-Little-Shrimp-Crew-0.7.4-linux.zip) (38 MB) and unzip it.
2. Open the folder `My-Little-Shrimp-Crew` and run `My-Little-Shrimp-Crew.x86_64`. If it doesn't start, open a terminal in that folder and run:

   ```sh
   chmod +x My-Little-Shrimp-Crew.x86_64
   ./My-Little-Shrimp-Crew.x86_64
   ```

You only need to download this once. At start, the program looks here for a newer version and gets it by itself. Keep the program (`.exe` or `.x86_64`) and the `.pck` file in one folder, and don't rename only one of them. An older copy called `movement-test` keeps updating itself too, with the same settings.

The game is in English and Turkish. Choose the language in the main menu.

## Normal or testing

A normal game starts with nothing. With **Testing** checked in the menu, there is a raft, and the crafting screen (C) gives every thing for free. In a game with friends, the host's choice counts.

## Play together

1. Connect all computers to the same home network.
2. One player clicks **Host for friends**.
3. The others wait a few seconds and click **Join the game at ...**.

Over the internet:

1. Everyone types the same **crew name** in the menu once. Choose one that strangers wouldn't guess.
2. One player clicks **Host for friends**.
3. The others wait a few seconds and click **Join the ... shrimp's game**.

A free public server (foxssake.studio, not ours) connects the players and sees their internet addresses. Everyone needs the same version.

## Keys

| Key | What it does |
| --- | --- |
| W A S D, mouse, Space | Walk, look, jump |
| E | Take or leave the helm, at the oar at the back |
| At the helm | A / D steer, W / S open and close the sail |
| E next to something on the ground | Pick it up |
| E at a palm tree | Shake it, so that a leaf or a coconut falls down. Hold E to go on |
| G | Put down what is in your claw |
| 1 to 4, mouse wheel | Take a slot of the inventory in your claw. The same number again puts it away. With a backpack there are 6 slots |
| C | Open or close crafting |
| Left mouse button | Use what is in your claw: throw a coconut to the +, eat a coconut half, swing a leaf, knock a stone sharp, cut a tree or a log. Hold it to go on cutting |
| H | Hide or show the help |
| F3 | Show or hide the frames per second (FPS) |
| F10 | Smooth edges: full looks best, fast gives more FPS |
| Space or E in the water | Climb aboard, next to the raft |
| V | First or third person |
| F1 / F2 | Narrower / wider field of view |
| Esc | Free the mouse, Esc again opens the menu |

Made with [Godot Engine](https://godotengine.org), see `GODOT-LICENSE.txt`.
