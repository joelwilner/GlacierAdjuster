# Toe & Moraine Mapper

A static web page (Leaflet) for these hand-mapping tasks:

1. **Adjust or confirm GLACIMONTIS toes** so that they sit where the geomorphology says the glacier ended.
2. **Label ICE-D:ALPINE moraine boulders** as LGM terminal, between, lateral, recessional or unsure.
3. **Mark ICE-D moraine termini** where a moraine was sampled along its laterals but not at its toe, and link each terminus to the boulders of that arc.

It covers the whole GLACIMONTIS catalog (16,618 toes on 10,088 outlines) and 9,388 ICE-D:ALPINE moraine samples. Base layers are Esri's World Hillshade (the "World Hillshade" layer in QGIS), a DEM stretched to the view, and satellite imagery. The DEM and the elevation readout are computed in the browser from AWS Terrain Tiles.

