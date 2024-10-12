Welcome to the minecraft_carpentry wiki!

# What's this all about?

Everybody else in the world can already make Minecraft mods. I'm late to the game.
My first mod is called "carpentry", and is a set of tools useful in construction projects.

## Datum

The first tool is called `datum`. A datum is a benchmark, or an origin marker, used in surveying, in construction, and in CAD.

Go to Modrinth and download "Carpentry 0.0.1". Install it. Then you have access to three commands.

### /datum

The command `/datum`, with no arguments, creates a datum block right where the player is standing. An overlay in the upper right
corner gives the datum's coordinates, and the player's distance from the datum in X, Y, Z, horizontal radius, and 3D radius (you know, spherical).

It also gives the player's direction from the datum as a compass heading. Not very useful. I'll figure out something better.

### /datum x y z

If you specify integer values for the datum location, like `datum 240 80 76`, the datum will be created at the location specified. The datum can hang in the air, or it can be buried underground.

### /datum remove

This removes the datum and erases the overlay.

You don't need to use `/datum remove`. If you specify a new datum, using either `/datum` or `/datum x y z`, the old datum is automatically moved.

In version 0.0.1, it's possible to destroy the datum block and the display will remain. It's a bug. I'll fix it. But for now, executing `/datum` followed by `/datum remove` will erase the display. Otherwise, you will get a zombie datum.
