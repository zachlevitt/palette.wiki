### Climate and weather (temp, precip)
  - [Climate Engine](https://app.climateengine.com/climateEngine)
    - Easy access to GEE datasets, weather data, etc
  - [CHIRPS rainfall](https://data.chc.ucsb.edu/products/CHIRPS-2.0/)
    - Daily global historical rainfall at good res for country level maps in NETCDF format
  - [U.S. Climate Normals](https://www.ncei.noaa.gov/products/land-based-station/us-climate-normals)
  - [Global Forecast System GFS](https://www.nco.ncep.noaa.gov/pmb/products/gfs/)
  - [Climate Reanalyzer](https://climatereanalyzer.org/wx/todays-weather/?var_id=t2anom&ortho=4&wt=1)
  - [NOAA products](https://www.nco.ncep.noaa.gov/pmb/products/)
    - [RTMA](https://www.nco.ncep.noaa.gov/pmb/products/rtma/) - real-time analysis of wind, temperature
    - [HRRR documentation](https://www.nco.ncep.noaa.gov/pmb/products/hrrr/hrrr.t00z.wrfsfcf00.grib2.shtml)
    - [HRRR data Google Cloud](https://console.cloud.google.com/marketplace/product/noaa-public/hrrr?project=python-232920&pli=1)
  - Precipitation
    - [Historical precip over the past month/year, NWS](https://water.weather.gov/precip/)
    - Data access up to month previous: https://data.eol.ucar.edu/cgi-bin/codiac/fgr_form/id=21.093
    - Data links: https://www.emc.ncep.noaa.gov/mmb/SREF/pcpanl/
    - [Observed rainfall](https://water.weather.gov/precip/download.php)
    - [Global drought monitor, SPEI](https://spei.csic.es/map/maps.html#months=1#month=0#year=2022)
  - Snow
    - Source at NOAA: Shawn Carter shawn.carter@noaa.gov, good source for snow depth 3 days out, but he has to send files individually on FTP server
    - [Forecast snow depth](https://www.nohrsc.noaa.gov/interactive/html/map.html?ql=station&zoom=&loc=33.19+N%2C+119.86+W&var=ssm_depth&dy=2023&dm=2&dd=25&dh=21&snap=1&o9=1&o12=1&o13=1&lbl=m&mode=pan&extents=us&min_x=-128.725&min_y=31.88333333333&max_x=-109.79166666667&max_y=42.533333333329&coord_x=+-119.86&coord_y=+++33.19&zbox_n=35.06649999999637&zbox_s=33.19683333332988&zbox_e=-116.52483333333548&zbox_w=-119.86183333333489&metric=0&bgvar=dem&shdvar=shading&width=800&height=450&nw=800&nh=450&h_o=0&font=0&js=1&uc=0)
    - [Observed](https://www.nohrsc.noaa.gov/snowfall_v2/)


### Fires
  - [NASA FIRMS: Archive download for points](https://firms.modaps.eosdis.nasa.gov/download/)<br>
  - [NASA FIRMS: Active fire data (also change over time)](https://firms.modaps.eosdis.nasa.gov/active_fire/)<br>
  - [NASA/USFS: active fire data](https://firms.modaps.eosdis.nasa.gov/usfs/active_fire/)<br>
  - [GeoMAC: historic fire perimeters thru April 2021](https://rmgsc.cr.usgs.gov/outgoing/GeoMAC/)<br>
  - [GeoMAC: Post April 2021](https://data-nifc.opendata.arcgis.com/)<br>


### Earthquake
  - [NOAA Significant Earthquakes](https://data.noaa.gov/metaview/page?xml=NOAA/NESDIS/NGDC/MGG/Hazards/iso/xml/G012153.xml&view=getDataView)
  - [USGS Significant earthquakes](https://earthquake.usgs.gov/earthquakes/browse/significant.php) 
  - [USGS Catalog](https://earthquake.usgs.gov/earthquakes/search/#%7B%22currentfeatureid%22%3A%22us7000krjx%22%2C%22mapposition%22%3A%5B%5B-38.27269%2C91.8457%5D%2C%5B26.58853%2C141.24023%5D%5D%2C%22autoUpdate%22%3A%5B%22autoUpdate%22%5D%2C%22feed%22%3A%22undefined_undefined%22%2C%22listFormat%22%3A%22default%22%2C%22restrictListToMap%22%3A%5B%5D%2C%22sort%22%3A%22largest%22%2C%22basemap%22%3A%22grayscale%22%2C%22overlays%22%3A%5B%22plates%22%5D%2C%22distanceUnit%22%3A%22km%22%2C%22timezone%22%3A%22local%22%2C%22viewModes%22%3A%5B%22list%22%2C%22settings%22%2C%22map%22%5D%2C%22event%22%3Anull%2C%22search%22%3Anull%7D)
  - [North Africa faults](https://github.com/GEMScienceTools/n_africa_active_faults)
  - [North Africa GEM earthquake model](https://hazard.openquake.org/gem/models/NAF/)
  - [Global Earthquake Model](https://www.globalquakemodel.org/product/global-risk-map)

### Smoke
  - [Google Cloud, Archived NOAA HRRR Smoke data](https://console.cloud.google.com/marketplace/product/noaa-public/hrrr?project=python-232920&pli=1)
  - [S3 bucket, archive](https://noaa-hrrr-bdp-pds.s3.amazonaws.com/index.html)
  - [SILAM: Global concentration in air](http://silam.fmi.fi/thredds/ncss/grid/i4f20-an/IS4FIRES-disp_best.ncd/pointDataset.html)
    -   [Source](http://is4fires.fmi.fi/)
  - [Data for today and yesterday](https://nomads.ncep.noaa.gov/pub/data/nccf/com/hrrr/prod/)
    - For example, /hrrr.t22z.wrfsfcf00.grib2 is for 6 p.m ET (22 UTC). For near surface smoke you are looking for the variable called MASSDEN or mass density (band 76)

### Satellite imagery
  - [MODIS regional-level 250m imagery](https://worldview.earthdata.nasa.gov/)
  - [LANDSAT 90m](https://landsat.usgs.gov/)
    - Or: [Sentinel Hub](https://apps.sentinel-hub.com/eo-browser/?zoom=10&lat=41.9&lng=12.5&themeId=DEFAULT-THEME#lat=41.90074384269173&lng=12.499008178710938&zoom=10)
  - [Sentinel 30m](https://apps.sentinel-hub.com/eo-browser/)
  - [NICAR20 imagery sources from Tim Wallace](https://github.com/timwallace/nicar20-imagery-sources)


### Land cover
  - [WorldCover 10m ESA land cover](https://viewer.esa-worldcover.org/worldcover/?language=en&bbox=-139.3970663187302,15.960599472365558,-54.090944878048674,53.328727928912656&overlay=false&bgLayer=MapBox_Satellite&date=2021-10-20&layer=WORLDCOVER_2020_MAP)
  - USGS NLCD

### DEM
  - [SRTM 30M](http://dwtkns.com/srtm30m/) - also available on GEE (broken)
  - [SRTM 90M](http://dwtkns.com/srtm/) - also available on GEE (broken)
  - [GEBCO worldwide bathymetry data](https://www.gebco.net/data_and_products/gridded_bathymetry_data/)
  - [open topography global_1km_relief_and_bathymetry](https://portal.opentopography.org/raster?opentopoID=OTSRTM.042013.4326.1)
  - [MERIT DEM](https://hydro.iis.u-tokyo.ac.jp/~yamadai/MERIT_DEM/) - also on GEE, 90m
  - [ArcticDEM](https://www.pgc.umn.edu/data/arcticdem/)
  - [REMA Antarctic DEM](https://www.pgc.umn.edu/data/rema/) - 2 meters
  - [EarthDEM](https://www.pgc.umn.edu/data/earthdem/) - 2 meters
  - pDemTools and xDem packages in python
  - [NOAA Digital Coast](https://coast.noaa.gov/dataviewer/#/lidar/search/) collection of DEM/Lidar for U.S. mostly on coasts
  - [OpenTopography SRTM downloader](https://portal.opentopography.org/raster?opentopoID=OTSRTM.082015.4326.1)

## Native lands data
  -[Native Land Information System](https://nativeland.info/)
  - [Land survey system polygons, BLM](https://catalog.data.gov/dataset/blm-national-public-land-survey-system-polygons-national-geospatial-data-asset-ngda)

## Abortion facility and CPC data
  - [Caitlin Myers' abortion facility database](https://osf.io/tj4ud/)
  - ANSIRH database
  - Reproaction database, geocoded, no mobile clinics

## urbanization
  - https://osf.io/fzv5e/
  - [Europe buildings](https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/DBSM/DBSM_Europe_R2023/)
    - https://publications.jrc.ec.europa.eu/repository/handle/JRC135616
    - https://isprs-archives.copernicus.org/articles/XLVIII-4-W7-2023/47/2023/isprs-archives-XLVIII-4-W7-2023-47-2023.pdf

## Population density
  - Global Human Settlements | https://ghsl.jrc.ec.europa.eu/download.php
  - Worldpop | https://www.worldpop.org/
  - Columbia (several) | https://sedac.ciesin.columbia.edu/data/sets/browse?facets=theme:population&facets=data-type:raster
  - Rasterized Census blocks | https://www.sciencebase.gov/catalog/item/57753ebee4b07dd077c70868
  - Facebook | https://data.humdata.org/dataset/highresolutionpopulationdensitymaps
  - Historical population dataset for the conterminous US |  https://figshare.com/articles/dataset/Historical_population_dataset_for_the_conterminous_US/5803110
  - Landscan | https://landscan.ornl.gov/ | good for U.S. 
  - Wildfire Risk to Communities | https://www.fs.usda.gov/rds/archive/catalog/RDS-2020-0060
  - Facebook thing ? | https://engineering.fb.com/2016/11/15/core-data/open-population-datasets-and-open-challenges/

### Buildings
  - Derived from AI buildings covering globe: https://sat-io.earthengine.app/view/gba | https://mediatum.ub.tum.de/1782307


### Projection tools
  - [ProjectionWizard](https://projectionwizard.org/)

### Gdal hillshades
  - [Rob Simmon](https://medium.com/@robsimmon/a-gentle-introduction-to-gdal-part-5-shaded-relief-ec29601db654)
