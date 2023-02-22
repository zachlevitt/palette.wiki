### Climate and weather (temp, precip)
  - [Climate Engine](https://app.climateengine.com/climateEngine)
    - Easy access to GEE datasets, weather data, etc
  - [CHIRPS rainfall](https://data.chc.ucsb.edu/products/CHIRPS-2.0/)
    - Daily global historical rainfall at good res for country level maps in NETCDF format
  - [U.S. Climate Normals](https://www.ncei.noaa.gov/products/land-based-station/us-climate-normals)
  - Global Forecast System [GFS](https://www.nco.ncep.noaa.gov/pmb/products/gfs/)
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
    = [Global drought monitor, SPEI](https://spei.csic.es/map/maps.html#months=1#month=0#year=2022)
  - Snow
    - Source at NOAA: Shawn Carter shawn.carter@noaa.gov, good source for snow depth 3 days out, but he has to send files individually on FTP server


### Fires
  - [NASA FIRMS: Archive download for points](https://firms.modaps.eosdis.nasa.gov/download/)<br>
  - [NASA FIRMS: Active fire data (also change over time)](https://firms.modaps.eosdis.nasa.gov/active_fire/)<br>
  - [NASA/USFS: active fire data](https://firms.modaps.eosdis.nasa.gov/usfs/active_fire/)<br>
  - [GeoMAC: historic fire perimeters thru April 2021](https://rmgsc.cr.usgs.gov/outgoing/GeoMAC/)<br>
  - [GeoMAC: Post April 2021](https://data-nifc.opendata.arcgis.com/)<br>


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
  - [SRTM 30M](http://dwtkns.com/srtm30m/) - also available on GEE
  - [SRTM 90M](http://dwtkns.com/srtm/) - also available on GEE
  - [GEBCO worldwide bathymetry data](https://www.gebco.net/data_and_products/gridded_bathymetry_data/)
  - [open topography global_1km_relief_and_bathymetry](https://portal.opentopography.org/raster?opentopoID=OTSRTM.042013.4326.1)

## Native lands data
  -[Native Land Information System](https://nativeland.info/)
  - [Land survey system polygons, BLM](https://catalog.data.gov/dataset/blm-national-public-land-survey-system-polygons-national-geospatial-data-asset-ngda)

## Abortion facility and CPC data
  - [Caitlin Myers' abortion facility database](https://osf.io/tj4ud/)
  - ANSIRH database
  - Reproaction database, geocoded, no mobile clinics

## urbanization
  - https://osf.io/fzv5e/

### Projection tools
  - [ProjectionWizard](https://projectionwizard.org/)
