# Rockwarden map data

Map tile archives (PMTiles) read by the Rockwarden app: land ownership and active mining claims for Arizona, Idaho, Nevada, Oregon, Utah and Washington.

Sources:

- Land ownership: U.S. Geological Survey, Protected Areas Database of the United States (PAD-US) 4.1.
- Mining claims: Bureau of Land Management, Mineral and Land Records System, claims not closed.
- State outlines: U.S. Census Bureau, TIGERweb.

These files are derived from public government records. They are approximate, can be out of date, and are not legal advice. A mining claim shown here marks a recorded claim in the area, not a surveyed boundary.

File names carry a content hash. A changed file gets a new name.

The files end in `.mvt` on purpose. GitHub Pages compresses unknown binary types, and a compressed response breaks the byte-range requests PMTiles readers make. The vector tile type is served as is. The content is a PMTiles archive.
