# Thermal properties of eroding permafrost coasts, northern Alaska

This repository estimates soil **thermal properties** along the Beaufort Sea coast of northern Alaska and maps them. It covers thermal conductivity, volumetric heat capacity, thermal diffusivity, latent heat and ice content, each in both the frozen and thawed state. The estimates are derived from the soil measurements of NSF project OPP-0436179, and the repository also compares them with shoreline erosion rates.

**[Open the interactive map](https://<username>.github.io/<repo>/)**: click any site to see its active-layer and permafrost properties, a conductivity–depth profile and its individual samples.

> **The thermal properties are model estimates, not measurements.** The source workbook contains moisture, bulk density, carbon, texture and erosion rates, but no measured thermal conductivity or heat capacity. The estimates come from those measurements using the Johansen (1975) / Côté & Konrad (2005) method (see [Method](#method)).

---

## Repository contents

```
.
├── thermal_properties_analysis.ipynb          # full workflow: data review → derivation → summaries → maps
├── NSF-OPP-0436179_DATA_REV_08_09_2021.xls    # source data (see Data source)
├── data/
│   ├── north_slope_land_ne10m.geojson         # Natural Earth 10 m land, clipped to the North Slope
│   ├── interactive_map_template.html          # template for the interactive map
│   ├── leaflet.js, leaflet.css                # Leaflet 1.9.4, embedded so the map works offline
└── outputs/
    ├── data_review_issues.csv                 # every data problem found and how it was handled
    ├── plotid_to_site_crosswalk.csv           # soil PlotID → location-sheet site mapping
    ├── samples_with_thermal_properties.csv    # one row per sample, measured + derived values
    ├── site_summary_thermal_properties.csv    # one row per site: AL / PF / all-sample medians
    ├── figures/                               # distributions, depth profiles, erosion relationships
    └── maps/
        ├── interactive_thermal_properties_map.html   # self-contained interactive map (offline)
        ├── maps_all_properties_panel.png             # 10-panel overview
        └── map_<property>.png                        # one static map per property
```

## Quick start

```bash
git clone https://github.com/<username>/<repo>.git
cd <repo>
pip install pandas numpy matplotlib xlrd jupyter
jupyter lab thermal_properties_analysis.ipynb      # or: jupyter nbconvert --to notebook --execute --inplace thermal_properties_analysis.ipynb
```

`xlrd` is needed to read the legacy `.xls` workbook. No other dependencies are needed: the maps use plain matplotlib, and the interactive map embeds Leaflet. The notebook runs in well under a minute and regenerates everything in `outputs/`.

## Data source

`NSF-OPP-0436179_DATA_REV_08_09_2021.xls` comes from NSF award OPP-0436179, *Collaborative Research: Flux and Transformation of Organic Carbon across the Eroding Coastline of Northern Alaska* (2005–2008). The PIs were C.-L. Ping (UAF), L. Guo (USM), Y. Shur (UAF) and M. T. Jorgenson.

| Sheet | Contents |
|---|---|
| `1 LOCATION AND EROSION RATE` | 72 sites: coordinates, shoreline type (Jorgenson & Brown 2005), geomorphic unit, photogrammetric erosion rates for 1950–2000, 1980–2000 and 1950–1980 (negative = retreat) |
| `2 SOIL PHYSIOCHEMICAL PROPS` | 1,357 samples: depth, gravimetric and volumetric moisture, dry bulk density, active layer vs permafrost, pH, EC, C, N, texture, cations, carbon stocks, bank height, ice-wedge volume |

Please cite the original data providers when using these data or any derived product.

## Method

1. **Data review.** The notebook harmonises sample-type labels, converts text entries (`ns`, `na`, `<1`, `85+`) to missing, and removes impossible values: bulk density ≤ 0.05 or > 2.65 g cm⁻³, and gravimetric moisture > 2000 %. It also matches soil `PlotID`s to location `UNIQUE_ID`s. Every action is logged in `outputs/data_review_issues.csv`.
2. **Volume fractions.** For each sample with moisture, density and carbon, the notebook calculates the volume fractions of mineral solids, organic solids and ice (frozen) or water (thawed). Organic matter is taken as 1.724 × total C. Where *v*ₛ + *v*ᵢ exceeds 1, which happens in ice-rich cores whose volume was under-measured, the sample is treated as ice-saturated if the sum is at most 1.5 and excluded if it is above 1.5.
3. **Thermal conductivity** uses Johansen / Côté–Konrad: *k* = *k*_dry + (*k*_sat − *k*_dry)·*K*ₑ. In this formula:
   - *k*_sat = *k*ₛ^(1−n)·*k*_fluid^n, where *k*_fluid is ice (2.24) in the frozen state or water (0.57) in the thawed state.
   - *k*_dry = χ·10^(−ηn).
   - *K*ₑ = κ*S*ᵣ / (1 + (κ−1)*S*ᵣ), with κ depending on the soil class: sand, silt/clay or organic.
   - The quartz fraction is approximated by the sand fraction.
4. **Volumetric heat capacity** is Σ *v*ⱼ(ρc)ⱼ, using 2.0 (mineral), 2.5 (organic), 4.18 (water) and 1.93 (ice) MJ m⁻³ K⁻¹. **Latent heat** is *w*·ρ_b·*L*_f with *L*_f = 333.7 kJ kg⁻¹. **Diffusivity** is *k*/*C*.
5. **Site summaries.** Site medians are computed separately for active-layer, permafrost and all samples, and then compared with the erosion rates using Spearman rank correlation.

All constants are in one dictionary, `P`, in section 4 of the notebook.

**Key assumptions.** All water is frozen below 0 °C, with no unfrozen water, so frozen *k* is an upper bound for fine-grained and saline soils. Total C stands in for organic C. Texture is filled from the nearest-depth sample in the same profile, otherwise from the same site, otherwise a default of 40 % sand. Thaw consolidation is not modelled.

## Results at a glance

Medians over 771 samples with derived properties:

| Property | Permafrost | Active layer |
|---|---|---|
| Thermal conductivity, frozen (W m⁻¹ K⁻¹) | 2.14 | 1.57 |
| Thermal conductivity, thawed (W m⁻¹ K⁻¹) | 0.73 | 0.67 |
| Volumetric heat capacity, frozen (MJ m⁻³ K⁻¹) | 1.95 | 1.79 |
| Volumetric heat capacity, thawed (MJ m⁻³ K⁻¹) | 3.48 | 2.82 |
| Volumetric ice content (m³ m⁻³) | 0.77 | 0.50 |
| Volumetric latent heat (MJ m⁻³) | 236 | 154 |

Across 43 sites, retreat from 1950 to 2000 is faster where permafrost ice content and latent heat are higher (Spearman ρ ≈ −0.55). It shows no relationship with bank height or ice-wedge volume (ρ ≈ 0). This is an exploratory screen, not a causal analysis.

![Overview maps](outputs/maps/maps_all_properties_panel.png)

## Known data issues

- **16 sites lack coordinates** and are not mapped. They include most Cape Halkett points, `BSC42`, `PbayT2-1-0`, `ELSN-ASC21-050`, and `BSC26_COL3-1`, whose latitude cell contains text. Add coordinates in `COORD_FIXES` in the notebook and rerun.
- **13 soil PlotIDs have no match in the location sheet**, e.g. `COL1-x`, `ELS-ER05`, `ELS-L13` and `PBAY3`. Several other matches are inferred from the names; these are marked *assumed* in `plotid_to_site_crosswalk.csv` and should be checked against the field notes.
- **Barter Island (`BAIS T1-1`) has carbon data but no moisture or density**, so no thermal properties can be derived for it.
- **34 samples report volumetric water/ice content above 100 %**, most of them from Cape Halkett E5/E6.

## Publishing the interactive map with GitHub Pages

The map is a single self-contained HTML file, so it needs no build step and no internet connection for tiles.

```bash
mkdir -p docs
cp outputs/maps/interactive_thermal_properties_map.html docs/index.html
git add docs/index.html && git commit -m "Update interactive map" && git push
```

Then go to **Settings → Pages → Build and deployment**, choose *Deploy from a branch*, and select `main` / `/docs`. The map will appear at `https://<username>.github.io/<repo>/`. After rerunning the notebook, repeat the `cp` and push to update it.

## References

- Côté, J. & Konrad, J.-M. (2005). A generalized thermal conductivity model for soils and construction materials. *Canadian Geotechnical Journal* 42(2), 443–458.
- de Vries, D. A. (1963). Thermal properties of soils. In *Physics of Plant Environment*, North-Holland, Amsterdam.
- Farouki, O. T. (1981). *Thermal Properties of Soils*. CRREL Monograph 81-1, U.S. Army Cold Regions Research and Engineering Laboratory.
- Johansen, O. (1975). *Thermal conductivity of soils*. PhD thesis, Norwegian Institute of Technology, Trondheim (CRREL Draft Translation 637, 1977).
- Jorgenson, M. T. & Brown, J. (2005). Classification of the Alaskan Beaufort Sea Coast and estimation of carbon and sediment inputs from coastal erosion. *Geo-Marine Letters* 25, 69–80.

## Third-party components

- [Leaflet](https://leafletjs.com) 1.9.4: BSD 2-Clause licence.
- [Natural Earth](https://www.naturalearthdata.com) 10 m land: public domain.

## Contact

mohammad akhsanul islam — University of Alaska Fairbanks, mislam24@alaska.edu
