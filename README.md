# Trails outside the United States

Roads, tracks, hiking trails and place names for the Trail PreRunner app, everywhere except the 50 U.S. states. The app downloads them from the [latest release](../../releases/latest), one small piece at a time.

**Data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors**, from the planet file of December 21, 2026. These files are a database derived from it and are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). You may copy, change and share them under the same license, with the same credit. The outline of the U.S. used to leave it out comes from [Overture Maps](https://overturemaps.org), also ODbL.

OpenStreetMap is made by volunteers. A trail in these files may be closed, private or gone. Mistakes are best fixed at [openstreetmap.org](https://www.openstreetmap.org).

## The files

One for every 10 by 10 degrees: `files/w_<x>_<y>.twb`, where x and y are longitude and latitude in tens of degrees, rounded down. All numbers are little-endian.

- `TWB1`, the date (double, seconds since 1970), x and y (int32), then 1,600 sizes (uint32): one for each cell of 0.25 degrees, west to east, then south to north. 0 means there's nothing.
- The cells, one after another, each packed by itself (xz). A cell has three lists: roads and tracks, hiking trails, place names. Each list is a count and four columns: numbers, tags, texts, points.

What was left out: paved roads, public roads that nobody recorded as unpaved or rough, unnamed roads shorter than 60 m and unnamed paths shorter than 40 m. Lines are simplified by up to 4 m.
