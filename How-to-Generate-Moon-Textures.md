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

***
# Customizing the Moon Textures
MoonTex has a lot of parameters that you can tweak if you don't like the way the default textures look.

## Image Size
The default size of the PNGs are 300 x 300 but you can change that by passing in a new image_size parameter. Image size can be either a single integer (for a square image) or a (width, height) tuple of positive integers.

```
from moontex import MoonTex

generator = MoonTex(image_size=500)

generator.export_cycle(".")
```

Here's a 300 x 300 Full Moon.

<img width="300" height="300" alt="1_SkqlRCA5jZ6tVNEDjxOePw" src="https://github.com/user-attachments/assets/66cef778-d62d-45a7-88d2-eaffd66e290d" />

And a 500 x 500 Full Moon.

<img width="500" height="500" alt="1_IDwuztBxEL-pEKTUXugNmw" src="https://github.com/user-attachments/assets/79003eab-60bc-4c53-98e8-5e68fe105dfc" />

## Background Color
You can use the bg_color parameter to change the color of the default black background that the moon is drawn onto. Background color must be an RBG tuple in the form of (r, g, b), where each value is between 0 and 255.

```
from moontex import MoonTex

generator = MoonTex(bg_color=(255, 0, 0)) #Red background!

generator.export_cycle(".")
```

Here's an image with a red background.

<img width="300" height="300" alt="1_knO8jQ8GGbJIZDccuzbl_A" src="https://github.com/user-attachments/assets/f8558982-91c9-4d94-8d3a-cd2fd09f642c" />

And one with a blue background.

<img width="300" height="300" alt="1_wQ3bRH0TWbYSeOyFIDezAg" src="https://github.com/user-attachments/assets/1c359f3e-7094-4d7b-8e9b-8a6937639878" />

## Noise Scale
Simplex noise is used to generate the moon texture. You can zoom the noise in and out by changing the noise scale parameter. It must be a positive float, and smaller values produce larger, smoother surface features.

```
from moontex import MoonTex

generator = MoonTex(noise_scale = 0.5)

generator.export_cycle(".")
```

This is what the noise_scale looks like at 0.2.

<img width="300" height="300" alt="1_ggV3s74vj2TltI3xhuM2VA" src="https://github.com/user-attachments/assets/2825651d-120b-49de-a9cd-f798fac651ab" />

Here's the noise_scale at 0.5.

<img width="300" height="300" alt="1_xQxcDkfalYKKcoIpsHCoOg" src="https://github.com/user-attachments/assets/dcce9421-4ae2-4edc-8b34-3b02c658c5ac" />

## Octaves
The octaves setting determines the number of noise layers that is applied to the texture. Octaves must be a positive integer, and higher values increase detail at the cost of performance.

```
from moontex import MoonTex

generator = MoonTex(octaves=1)

generator.export_cycle(".")
```

This is an image with 1 octave.

<img width="300" height="300" alt="1_-_Xt-Bpv3cKjgtbnSZ3I5Q" src="https://github.com/user-attachments/assets/1e2763ba-d7d5-4624-8d9a-7bc9c0d7473c" />

And an image with 10 octaves.

<img width="300" height="300" alt="1_asVun5FaPCkeyTTImWFU0g" src="https://github.com/user-attachments/assets/31212bd0-51ae-4903-b415-fbfc69bbafc6" />

## Persistence
Persistence determines how much each octave affects the texture generation. The higher the value, the rougher the texture will be. It must be a float between 0.0 and 1.0.

```
from moontex import MoonTex

generator = MoonTex(persistence=.1)

generator.export_cycle(".")
```

Here is 0.1 persistence.

<img width="300" height="300" alt="1_fOx_FKuut58d1gvhsc8CEw" src="https://github.com/user-attachments/assets/f6340313-f20e-4b86-af6e-41c181f5e0b9" />

And 1.0 persistence.

<img width="300" height="300" alt="1_y2fSpnspInBYyfPuOHTjhg" src="https://github.com/user-attachments/assets/f5f27d3c-394e-4236-96d1-81e6e0d9e636" />

## Lacunarity
Lacunarity controls how quickly detail increases as you add more octaves. It must be a positive float.

```
from moontex import MoonTex

generator = MoonTex(lacunarity=1)

generator.export_cycle(".")
```

Here's a lacunarity of 1.

<img width="300" height="300" alt="1_-_Xt-Bpv3cKjgtbnSZ3I5Q (1)" src="https://github.com/user-attachments/assets/8f7cbb8a-2ee3-4357-a9d5-3be25d2276cf" />

And a lacunarity of 10.

<img width="300" height="300" alt="1_7HUML_zh8uzpU4Er3qz6-Q" src="https://github.com/user-attachments/assets/b7e94dfb-51f4-4082-abad-7692d0427801" />

## Seed
The seed is the main setting that differentiates the generated images from one another. The seed can be set to any integer.

```
from moontex import MoonTex

generator = MoonTex(seed=5000)

generator.export_cycle(".")
```

Here's a seed of 0.

<img width="300" height="300" alt="1_SkqlRCA5jZ6tVNEDjxOePw (1)" src="https://github.com/user-attachments/assets/581b35f8-a6db-4ffa-90c5-7e7959bff709" />

And a seed of 5000.

<img width="300" height="300" alt="1_FK_bcNdW03rnR1wcgMfWsA" src="https://github.com/user-attachments/assets/89512ae4-bccd-46ec-9e54-7379454808dd" />

## Intensity
Intensity controls how strong the crater texture is on the moon. The higher the value, the darker and more noticeable the moon craters are. It must be a float between 0.0 and 1.0.

```
from moontex import MoonTex

generator = MoonTex(intensity=.1)

generator.export_cycle(".")
```

Here is an intensity of 0.1.

<img width="300" height="300" alt="1_Cvd4lUzlIvxE65QlUL2vAw" src="https://github.com/user-attachments/assets/3f4990f4-fc19-4f34-9fb7-5db3f0827eb0" />

And an intensity of 1.

<img width="300" height="300" alt="1_rBOGiF6Q2FJoE-LEoP5buQ" src="https://github.com/user-attachments/assets/5362b219-ccff-4324-8217-f2bc9e34854c" />

## Invert Crater Noise
Invert crater noise swaps which parts of the noise are treated as craters and which are treated as the flat surface. It can be set to True or False.

```
from moontex import MoonTex

generator = MoonTex(invert_crater_noise=False)

generator.export_cycle(".")
```

This image does not invert the crater noise.

<img width="300" height="300" alt="1_7wRXG-jVjO361cXjrpGwrw" src="https://github.com/user-attachments/assets/b06033f6-3fee-4f8b-a6f4-765070354124" />

This image does.

<img width="300" height="300" alt="1_SkqlRCA5jZ6tVNEDjxOePw (2)" src="https://github.com/user-attachments/assets/463f8eb6-aa15-4b2e-9f02-5c8f73a4cbb7" />

## Brightness
Brightness controls how light or dark the moon can be overall. You'll need to pass in a minimum value and a maximum value. The values have to be between 0 and 255.

```
from moontex import MoonTex

generator = MoonTex(brightness=(0, 255))

generator.export_cycle(".")
```

Here's a brightness between 0 and 255.

<img width="300" height="300" alt="1_AXiCC4vuKtEJJ-jxmyBgCQ" src="https://github.com/user-attachments/assets/7681d890-307c-4dc9-9856-cf9a7fa2a72d" />

And a brightness between 128 and 255.

<img width="300" height="300" alt="1_hIQIDPdzLtHQzOQ4LhyxoA" src="https://github.com/user-attachments/assets/9f3b981f-98c8-42e0-9aab-fe5ee8884441" />

## Transparent Background
There may be times where you don't want the background that's behind the moon texture. If that's the case, you can set the transparent_background parameter to True.

```
from moontex import MoonTex

generator = MoonTex(seed=600, transparent_background=False)

generator.export_cycle(".")
```

Here's an image with a background.

<img width="300" height="300" alt="1_ksn9efOKX99G0DBhvn6EOg" src="https://github.com/user-attachments/assets/5b2bebe8-5038-4f68-925f-a5c860e91b4a" />

And an image without one.

<img width="300" height="300" alt="1_KvntNpIPJT6DLOzFotDhWg" src="https://github.com/user-attachments/assets/31834216-826d-48a1-84c8-d1aa52ca139a" />

## Padding
Padding controls how much empty space is left around the moon inside the image. It must be a non-negative integer.

```
from moontex import MoonTex

generator = MoonTex(padding=10)

generator.export_cycle(".")
```

Here's a padding of 10.

<img width="300" height="300" alt="1_uCbtF0an-a3bRhw60ibwqg" src="https://github.com/user-attachments/assets/8319f512-1614-438f-b4f6-aa3eef1211b5" />

And a padding of 20.

<img width="300" height="300" alt="1_29W8aCHOCGdGCDxVojgcfw" src="https://github.com/user-attachments/assets/00e413d7-1cf0-40e7-84a5-3ccc84745d24" />

## Shadow Factor
Shadow factor controls how dark the shadowed side of the moon is. The higher the number, the lighter it is. It must be a float between 0.0 and 1.0.

```
from moontex import MoonTex

generator = MoonTex(shadow_factor=.1)

generator.export_cycle(".")
```

Here is a shadow factor of 0.1.

<img width="300" height="300" alt="1_bO1JY5h32bK5gnOq3xS6ww" src="https://github.com/user-attachments/assets/b30a423e-7d64-482f-900f-91ca648b1bbe" />

And a shadow factor of 0.5.

<img width="300" height="300" alt="1_sXqxBxHglS9WRW9h8EzrBg" src="https://github.com/user-attachments/assets/3c69af7c-c62e-4e40-ab8c-959161ac83ea" />

***
# Conclusion
MoonTex is designed to be flexible and easy to customize, and these parameters give you full control over how your moon textures look.

***
# Related
* [MoonTex Studio](https://payhip.com/b/tWdQj): A visual GUI built on top of the MoonTex library that allows you to design, preview, and export procedural moon phases and full lunar cycles without writing code.