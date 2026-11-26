# PMC-Eight object catalog (`catalog.csv`)

The deep-sky and star catalog used by **Envision the Heavens&trade;**, published
unchanged so the PMC-Eight ESP32 mount's **Hand control** page can search it and
GoTo / Sync through ASCOM Alpaca. It is **not stored in the mount**: the page
downloads it from here while your phone or PC has internet, keeps it in the
browser, and offers to save it to your Downloads as `catalog.csv` for use at the
telescope (**Load from file** on the mount's own Wi-Fi).

- **13,578 entries:** Messier, NGC, IC, Caldwell, Herschel 400, Sharpless, dark
  nebulae, bright and named stars, doubles, and meteor radiants.
- **Coordinates:** J2000, RA in decimal hours, Dec in decimal degrees; proper
  motion in mas/yr (pm_ra is mu-alpha x cos(delta)); visual magnitude (blank when
  unknown).
- **Format:** one header row, every field quoted:
  `"Name","RA_Hours","Dec_Degrees","pm_ra","pm_dec","Visual Magnitude"`.
  The Name carries the other designations: `"M 31 (Andromeda Galaxy - G-S - Messier M31)"`.
- **Tags:** `catalog-vN`. Each tag is a fixed copy of Envision's catalog at that
  time; a mount's page asks for one tag and never sees it change.

Copied from Envision's `ExplorestarsLite.Pwa/wwwroot/catalog.csv` without edits.
Planets, the Sun and the Moon are not in this file -- the page computes them.

---

The provenance and credits below are copied from Envision's LICENSES.md.

## Object catalog (`catalog.csv`) provenance

Portions of the original object database were derived from the **Explore
Scientific&trade; ExploreStars&trade;** database and are used with
permission from Explore Scientific. The bundled Envision
catalog has since been curated, normalized, corrected, and augmented using
public astronomical catalogues and reference services, including ESA
Hipparcos/Tycho, the Yale Bright Star Catalog where applicable, RNGC/IC,
SIMBAD/CDS, and other public astronomical resources.

The sections that follow record the specific external sources contributing
to the curated catalog.

---

## Star data &mdash; ESA Hipparcos / Tycho-II

Stellar entries in `catalog.csv` and the chart's `stars_mag6.json` are
derived from the European Space Agency (ESA) **Hipparcos** and
**Tycho-II** catalogues, used in accordance with the ESA data policy.

- **Credit:** ESA / Hipparcos / Tycho
- **Catalogue references:**
  - Hipparcos Catalogue (1997): VizieR I/239
  - Tycho-II Catalogue (2000): VizieR I/259

Star positions, proper motions, magnitudes and HIP / HD / HR
cross-references of about 250 entries were corrected against the **HYG
database v4.0** (David Nash, astronexus; CC BY-SA 4.0;
https://codeberg.org/astronexus/hyg), itself compiled from Hipparcos,
Yale Bright Star and Gliese (`tools/fix_catalog_from_hyg.py`).

Cross-reference identifiers used to label catalogue entries &mdash;
**Bayer**, **Flamsteed**, **SAO**, **HD / Harvard**, **DM**,
**BD / CD / CPD**, **GSC** &mdash; are public-domain naming systems and
require no additional attribution. They are listed here for transparency.

---

## Deep-sky objects &mdash; RNGC / IC

Non-stellar entries in `catalog.csv` originated with the legacy
ExploreStars catalog and trace to the **Revised New General Catalogue
(RNGC)** and the **Index Catalogue (IC)** &mdash; both in the public
domain.

---

## Acknowledgments

The catalog has been augmented with cross-references and additional
entries curated using **SIMBAD** (operated at CDS, Strasbourg, France)
and other public astronomical resources.

- SIMBAD: <https://simbad.u-strasbg.fr/simbad/>

SIMBAD's published acknowledgment line is intended for academic
publications; this courtesy credit is included here for transparency
about how the catalog was curated.
