# Introduction
In this tutorial, we'll generate noise-based moon textures using the [MoonTex](https://github.com/BriannaLadson/MoonTex) library.

This is a simple, accessible way for you to create realistic moon textures for use in your projects.

***
# Installing MoonTex & Dependencies
Before getting started we have to install the [MoonTex](https://pypi.org/project/moontex/) library along with the [pillow](https://pypi.org/project/pillow/) and [noise](https://pypi.org/project/noise/) library.

Open your command prompt and enter the following:
```
pip install moontex pillow noise
```

***
# Creating the MoonTex Generator
Before creating any textures you have to import MoonTex.

```
from moontex import MoonTex
```

Then you have to initialize the MoonTex class.

```
from moontex import MoonTex

generator = MoonTex()
```

***
# Generating Moon Phase Textures
In order to generate and create a PNG of a single moon phase, you would use the export_png method.

All you have to do is pass in an output path and the desired moon phase.

```
from moontex import MoonTex

generator = MoonTex()

generator.export_png("new_moon.png", phase="New Moon")
```

Here's what the PNG looks like.

<img width="300" height="300" alt="1_cZBJkvyK4q3KsFweHV1BTQ" src="https://github.com/user-attachments/assets/c537a828-e22c-485f-b4eb-ce4b83584c3d" />

By default, MoonTex includes all 8 of the standard moon phases:
* New Moon
* Waxing Crescent
* First Quarter
* Waxing Gibbous
* Full Moon
* Waning Gibbous
* Last Quarter
* Waning Crescent

If you wanted to export all of the moon phases, you could do each individually using export_png.

```
from moontex import MoonTex

generator = MoonTex()

generator.export_png("new_moon.png", phase="New Moon")
generator.export_png("waxing_crescent.png", phase="Waxing Crescent")
generator.export_png("first_quarter.png", phase="First Quarter")
generator.export_png("waxing_gibbous.png", phase="Waxing Gibbous")
generator.export_png("full_moon.png", phase="Full Moon")
generator.export_png("waning_gibbous.png", phase="Waning Gibbous")
generator.export_png("last_quarter.png", phase="Last Quarter")
generator.export_png("waning_crescent.png", phase="Waning Crescent")
```

But a simpler way would be to just use the export_cycle method. You can just pass in the desired output directory.

```
from moontex import MoonTex

generator = MoonTex()

generator.export_cycle(".")
```