# YoderOS builds

The launcher itself lives in the source repository; this one carries what you download.

## Latest build

[**releases/latest**](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/latest) always
points at the newest build, and the launcher's own update check reads `update.json`.

Builds are named after the moment they were made — `2026.12.22.1342`, in Mountain time — so the release
list sorts in the order the builds happened, and the date tells you when a build was made.

## Map files

One archive per zoom band. The launcher draws every archive in its folder, each over the zooms the
shallower one leaves free, so install as many as you like and they fit together.

| file | zooms | size | what it covers |
|---|---|---|---|
| [world.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/world.pmtiles) | 0-5 | 55 MB | the whole planet: countries, cities, rivers, lakes |
| [north-america.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/north-america.pmtiles) | 6-8 | 152 MB | US, Canada and Mexico: states, capitals, interstates |
| [colorado.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/colorado.pmtiles) | 9-14 | 303 MB | one state at full detail |
| [colorado-dem.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/colorado-dem.pmtiles) | 0-11 | 177 MB | Colorado's elevation, for hillshading and the 3D terrain tilt |

Copy them into `Android/data/com.yoderos.launcher/files/`, or let the Offline map page fetch them for you.

The terrain archive is not a band. It carries elevation in the pixels instead of roads, and the launcher
uses it for the shading under the bands and for the tilt, so it never draws on its own and never covers
anything. Keep one terrain archive in the folder: if there are two, which one the launcher picks is up to
the filesystem.
