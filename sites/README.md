# PMC-Eight place list (`pmc8-sites.bin`)

The town and ZIP list behind **Find your location** on the PMC-Eight ESP32
mount's setup page (Mount & site → Site). It is **not stored in the mount**:
the page downloads it from here while your phone or PC has internet and saves it
to your **Downloads** as `pmc8-sites.bin`. At the telescope, on the mount's own
Wi-Fi with no internet, press **Load from file** and pick that file.

- **55,914 places:** every town of 15,000 people or more worldwide, plus every
  US post-office town.
- **US ZIPs:** each ZIP maps to its own post-office town, or the nearest one with
  the same clock (UTC offset and daylight-saving rule).
- **Accuracy:** positions are to 0.0001° (about 11 m) -- the town centre, which is
  fine for setting a mount's site before you sync.
- **Size:** 1.45 MB, about 700 KB when compressed in transit.

Format: SCT2 (tag `sites-v2` and later; `sites-v1` was SCT1 at 0.01°), little-endian, documented with its generator in the mount firmware's
`tools/sitesdb/` folder.

## Data sources and credit

- Town names and positions: **GeoNames** (https://www.geonames.org/), licensed
  under **Creative Commons Attribution 4.0** (CC BY 4.0), via the `geonamescache`
  Python package.
- US ZIP codes: the `zipcodes` Python package (MIT).

The list has been modified from these sources: it was selected, deduplicated,
rounded to 0.0001° and packed into a binary table.
