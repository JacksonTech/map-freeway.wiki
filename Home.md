# Freeway
A gritty urban map for the Unvanquished project.

# Changelog (most recent first)

## Alpha 1 (released 6/24/2015)
* Create main outdoor arena
* Establish general atmosphere

# Roadmap

## Alpha 2:
* Finalize layout
* Create building interiors
* Place bases
* Add at least one elevator

## Beta 1:
* Add detail to individual rooms
* Source textures, models, and sounds for city
* Refine gameplay

# Download
[Alpha 1](https://jacksontech.net/map-freeway_a1.pk3) (6/24/2015)

# Current Screenshot (6/30/2015)
![Screenshot](raw/screenshots/screenshots/freeway11.jpg)

# Older Screenshots (newest first)
* [Freeway 10](../raw/screenshots/screenshots/freeway10.jpg)
* [Freeway 9](../raw/screenshots/screenshots/freeway9.jpg)
* [Freeway 8](../raw/screenshots/screenshots/freeway8.jpg)
* [Freeway 7](../raw/screenshots/screenshots/freeway7.jpg)
* [Freeway 6](../raw/screenshots/screenshots/freeway6.jpg)
* [Freeway 5](../raw/screenshots/screenshots/freeway5.jpg)
* [Freeway 4](../raw/screenshots/screenshots/freeway4.jpg)
* [Freeway 3](../raw/screenshots/screenshots/freeway3.jpg)
* [Freeway 2](../raw/screenshots/screenshots/freeway2.jpg)
* [Freeway 1](../raw/screenshots/screenshots/freeway1.jpg)
* [Freeway 0](../raw/screenshots/screenshots/freeway0.jpg)

# Q3map2 compilation flags
## FAST (testing):
        bsp: -leaktest  -meta -samplesize 16
        visoptions:     -hint -vis -saveprt
        lightoptions:   -light -lightmapsearchpower 3 -fast -bounce 4 -bouncescale 2 -shade -samples 2 -patchshadows -lightmapsize 1024 -deluxe

## FINAL (beauty shots):
        bsp: -leaktest  -meta -samplesize 4
        visoptions:     -hint -vis -saveprt
        lightoptions:   -light -lightmapsearchpower 3 -fast -bounce 16 -bouncescale 2 -shade -samples 3 -patchshadows -lightmapsize 1024 -deluxe -bouncegrid


