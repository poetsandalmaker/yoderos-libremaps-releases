# YoderOS builds

The launcher itself lives in the source repository; this one carries what you download.

## Latest build

[**releases/latest**](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/latest) always
points at the newest build, and the launcher's own update check reads `update.json`.

The release list is ordered by tag name, not by date, so `v1.0-alpha103` sits below `v1.0-alpha88`. Use the
link above rather than scrolling the list.

## Map files

One archive per zoom band. The launcher draws every archive in its folder, each over the zooms the
shallower one leaves free, so install as many as you like and they fit together.

| file | zooms | size | what it covers |
|---|---|---|---|
| [world.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/world.pmtiles) | 0-5 | 55 MB | the whole planet: countries, cities, rivers, lakes |
| [north-america.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/north-america.pmtiles) | 6-8 | 152 MB | US, Canada and Mexico: states, capitals, interstates |
| [colorado.pmtiles](https://github.com/poetsandalmaker/yoderos-libremaps-releases/releases/download/maps-v1/colorado.pmtiles) | 9-14 | 303 MB | one state at full detail |

Copy them into `Android/data/com.stradaos.launcher/files/`, or let the Offline map page fetch the first
two for you.
