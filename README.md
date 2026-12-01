# California Grasslands & Threatened Terrestrial Mammal Habitat Analysis

A GIS and conservation biology spatial analysis built in **ArcGIS Pro** evaluating how heavily California’s threatened and endangered terrestrial mammals rely on annual and perennial grassland habitats, and where those overlapping ranges cluster statewide.

## Ecological Question
What percentage of California’s listed threatened and endangered terrestrial mammals rely primarily on grassland ecosystems, and how are their grassland-overlapping ranges distributed across the state?

## Data Sources & Tools
* **Software:** ArcGIS Pro (migrated from ArcGIS Online to handle large statewide raster geoprocessing efficiently)
* **Vegetation Data:** CAL FIRE Fire and Resource Assessment Program (FRAP) — *Vegetation by Wildlife Habitat Relationships (WHR)* 2022 statewide raster
* **Species Range Data:** IUCN Red List of Threatened Species — California threatened and endangered terrestrial mammal GeoPackage
* **Basemap:** Esri Dark Gray Canvas

## Spatial Workflow
1. **Raster Filtering:** Used **Extract by Attributes** on the CAL FIRE WHR raster to isolate pixels classified strictly as *Annual Grassland* or *Perennial Grassland*.
2. **Vector Conversion:** Converted the filtered raster to vector features via **Raster to Polygon** (with *Simplify Polygons* enabled for rendering performance).
3. **Spatial Overlay:** Ran **Pairwise Intersect** between the simplified grassland polygons and IUCN species ranges to map exact overlap zones.
4. **Quantitative Analysis:** Executed **Tabulate Intersection** (IUCN species ranges as input zones, grassland types as input classes) to calculate the percentage of each species' range covered by annual vs. perennial grasslands.

## Key Maps

### Statewide Grassland Distribution & Mammal Habitat Overlap
![Statewide Distribution of California Grasslands and Mammal Overlap](ca_grassland_overlap.png)

### Individual Threatened & Endangered Mammal Ranges
![Threatened and Endangered Terrestrial Mammal Species Ranges](mammal_species_ranges.png)

## Quantitative Results

None of the six listed mammals exceeded a 50% primary-reliance threshold across their full mapped IUCN range, though three San Joaquin Valley species showed substantial grassland overlap—almost entirely within non-native **annual grasslands** rather than native perennial grasslands:

| Species | Annual Grassland (%) | Perennial Grassland (%) | Total Grassland Overlap (%) |
| :--- | :---: | :---: | :---: |
| **Giant Kangaroo Rat** | 42.13% | 0.03% | **42.16%** |
| **San Joaquin Antelope Squirrel** | 33.05% | 0.05% | **33.10%** |
| **Fresno Kangaroo Rat** | 25.79% | 0.07% | **25.86%** |
| **White-Eared Pocket Mouse** | 14.56% | 0.03% | **14.59%** |
| **Salt Marsh Harvest Mouse** | 7.82% | 0.05% | **7.88%** |
| **Stephens's Kangaroo Rat** | 6.40% | 1.04% | **7.44%** |

## Key Takeaways & Limitations
* **Geographic Hotspots:** Overlap clusters heavily in three regions—the **western/southern San Joaquin Valley** (Giant Kangaroo Rat, San Joaquin Antelope Squirrel, Fresno Kangaroo Rat), **Southern California / Inland Empire** (Stephens's Kangaroo Rat, White-Eared Pocket Mouse), and the **San Francisco Bay Area** (Salt Marsh Harvest Mouse).
* **Conservation Implications:** Because roughly 88% of California’s grasslands are privately owned and overlap occurs predominantly in annual grasslands within agricultural regions, effective conservation requires private landowner incentives in the Central Valley.
* **Methodological Limitations:** IUCN range polygons represent broad extents of occurrence rather than fine-scale occupancy, meaning they include interspersed farmland and urban infrastructure that dilute calculated grassland reliance percentages. Future work could incorporate fine-scale occurrence records and protected-area land-ownership layers.

## Full Report
* [Read the full technical write-up (PDF)](CA_Grasslands_Mammals_Report.pdf)
