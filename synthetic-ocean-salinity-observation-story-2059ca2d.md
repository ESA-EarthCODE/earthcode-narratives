# Ocean Salinity Dynamics and Marine Biogeochemistry <!--{ as="img" mode="hero" src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1280&h=720&q=80" }-->
#### Investigating global sea surface salinity patterns, thermohaline circulation, and nutrient transport across open and coastal seas. Photo by [Sean Oulashin](https://unsplash.com/@oulashin?utm_source=eox_hub&utm_medium=referral) on [Unsplash](https://unsplash.com/?utm_source=eox_hub&utm_medium=referral)

## Marine Balance: Salinity, Currents, and Primary Productivity
Sea surface salinity (SSS) is an essential ocean variable that directly governs water density, thermohaline circulation, and the global water cycle. By tracking variations in salinity alongside water temperature and biogeochemical nutrients, Earth observation platforms deliver critical insights into climate change impacts on ocean ecosystems.

### Catalog Datasets vs. Official Narratives

To ensure transparency in our Earth observation sources, this exploration distinguishes between platform catalog indicators and existing official narratives:

1. **Catalog Dataset / Indicator**: From the curated ocean catalog, the primary available layer is **[Ocean Nutrients (Nitrate)](https://wmts.marine.copernicus.eu/)** (`copernicus-marine-nutrients`), providing monthly biogeochemical forecasts of nitrate concentrations across open and coastal Mediterranean waters via the Copernicus Marine Service.
2. **Official Platform Narrative**: The dashboard catalog features the official narrative:
   - [Understanding climate change effects on water temperature and ocean currents is vital to managing these resources](https://ESA-eodashboards.github.io/eodashboard-narratives/ocean-colours.md), produced in collaboration between ESA, NASA, and JAXA on the [EO Dashboard](https://eodashboard.org/).

Together, monitoring salinity gradients and biogeochemical nutrients allows researchers to anticipate changes in phytoplankton blooms and marine biomass health.

## Interactive Marine Biogeochemistry & Coastal Nutrient Observation <!--{ as="eox-map" zoom=6 center=[12.56,41.87] layers='[{"type":"Tile","properties":{"id":"terrain-light","title":"Terrain Light"},"source":{"type":"WMTSCapabilities","url":"https://tiles.maps.eox.at/wmts/1.0.0/WMTSCapabilities.xml","layer":"terrain-light_3857","attributions":"<a href=\"https://maps.eox.at\" target=\"_blank\">\u00a9 Terrain Light by EOX IT Services GmbH</a>, \u00a9 <a href=\"https://www.openstreetmap.org/copyright\" target=\"_blank\">OpenStreetMap</a>","crossOrigin":"anonymous"}},{"type":"Tile","properties":{"id":"marine-nutrients","title":"Ocean Nutrients (Nitrate)","layerControlExpand":true,"layerControlToolsExpand":true,"layerLegend":{"title":"Nitrate Concentration (\u00b5mol/l)","domain":[0,1,2.5,5,10],"range":["#313695","#74add1","#ffffbf","#fdae61","#d73027"]}},"source":{"type":"WMTSCapabilities","url":"https://wmts.marine.copernicus.eu/teroWmts/GLOBAL_ANALYSISFORECAST_BGC_001_028/cmems_mod_glo_bgc-nut_anfc_0.25deg_P1M-m_202311?service=WMTS&request=GetCapabilities","layer":"GLOBAL_ANALYSISFORECAST_BGC_001_028/cmems_mod_glo_bgc-nut_anfc_0.25deg_P1M-m_202311/no3","crossOrigin":"anonymous","attributions":"<a href=\"https://browser.dataspace.copernicus.eu/\" target=\"_blank\">\u00a9 Copernicus Sentinel data</a>"}}]' controls='{"Attribution":{"collapsible":true},"LoadingIndicator":{"type":"small"}}' }-->

## Scientific Outlook & Data Provenance
Long-term monitoring of sea surface salinity alongside biogeochemical indicators like nitrate concentrations illuminates shifts in water mass stability, upwelling intensity, and nutrient availability for primary producers. As climate change alters regional precipitation, evaporation balances, and ice melt, satellite constellations and biogeochemical modeling remain vital tools for sustainable ocean stewardship.

### Data Sources & References
- **Copernicus Marine Service**: [Ocean Nutrients (Nitrate) Forecast](https://wmts.marine.copernicus.eu/) — Global Analysis and Forecast Biogeochemical Product (`GLOBAL_ANALYSISFORECAST_BGC_001_028`).
- **Trilateral EO Dashboard**: Official narrative [Understanding climate change effects on water temperature and ocean currents is vital to managing these resources](https://ESA-eodashboards.github.io/eodashboard-narratives/ocean-colours.md).
- **EOxMaps Basemap Services**: [Terrain Light Basemap](https://maps.eox.at) by EOX IT Services GmbH.

### Image Credits
- Cover photo by [Sean Oulashin](https://unsplash.com/@oulashin?utm_source=eox_hub&utm_medium=referral) on [Unsplash](https://unsplash.com/?utm_source=eox_hub&utm_medium=referral).

*This story is an AI-generated draft. Verify scientific data and satellite visualizations independently.*

## Global Sea Surface Salinity Observation (SMOS & Copernicus Marine Physics) <!--{ as="eox-map" zoom=3 center=[-15.0,28.0] layers='[{"type":"Tile","properties":{"id":"terrain-light","title":"Terrain Light"},"source":{"type":"WMTSCapabilities","url":"https://tiles.maps.eox.at/wmts/1.0.0/WMTSCapabilities.xml","layer":"terrain-light_3857","attributions":"<a href=\"https://maps.eox.at\" target=\"_blank\">\u00a9 Terrain Light by EOX IT Services GmbH</a>, \u00a9 <a href=\"https://www.openstreetmap.org/copyright\" target=\"_blank\">OpenStreetMap</a>","crossOrigin":"anonymous"}},{"type":"Tile","properties":{"id":"sea-surface-salinity","title":"Sea Surface Salinity (SMOS / CMEMS Reanalysis)","layerControlExpand":true,"layerControlToolsExpand":true,"layerLegend":{"title":"Practical Salinity Unit (PSU)","domain":[30,33,35,37,39],"range":["#313695","#74add1","#e0f3f8","#fdae61","#d73027"]}},"source":{"type":"WMTSCapabilities","url":"https://wmts.marine.copernicus.eu/teroWmts/GLOBAL_MULTIYEAR_PHY_001_030?service=WMTS&request=GetCapabilities","layer":"GLOBAL_MULTIYEAR_PHY_001_030/cmems_mod_glo_phy_my_0.083deg_P1D-m_202311/so","crossOrigin":"anonymous","attributions":"<a href=\"https://marine.copernicus.eu/\" target=\"_blank\">\u00a9 Copernicus Marine Service (CMEMS) & ESA SMOS</a>"}}]' controls='{"Attribution":{"collapsible":true},"LoadingIndicator":{"type":"small"}}' }-->