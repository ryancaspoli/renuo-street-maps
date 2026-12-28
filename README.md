# Street and path maps for running routes

Small map files that a running app can read a piece at a time. They hold streets, paths, their names and ground heights for
the lower 48 US states and the areas just across the border.

The files are in a folder per Overture release, one per zoom-7 map square, named `7-X-Y.rns`. A published file is never changed;
newer maps get a new folder.

## Format

Each file starts with `RNS1`, then an index of 1,024 entries (32 by 32 zoom-12 squares, row by row). An entry is two
little-endian 32-bit numbers: where the square starts and how many bytes it has. Each square is raw deflate data, so an app can
fetch just the ones it needs with an HTTP range request.

## Credits and license

- Streets and paths: © OpenStreetMap contributors, Overture Maps Foundation (release 2026-12-16.0). These files are made
  available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Overture's list of
  sources is at [docs.overturemaps.org/attribution](https://docs.overturemaps.org/attribution/).
- Ground heights: [Terrain Tiles on AWS](https://registry.opendata.aws/terrain-tiles/), from 3DEP and SRTM (courtesy of the U.S.
  Geological Survey), ETOPO1 (NOAA), GMTED2010 and other public sources. The full list is in the
  [Terrain Tiles attribution](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).

Map data has mistakes. Look before you cross, and follow the signs where you are.
