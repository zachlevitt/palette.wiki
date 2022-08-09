[GDAL cheat sheet from Derek Watkins](https://github.com/dwtkns/gdal-cheat-sheet)

### prepare raster for blender
    gdalwarp -t_srs '+proj=aea +lat_0=33.790633 +lon_0=67.6757813 +lat_1=28.9919149 +lat_2=38.5893511 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs +type=crs' -overwrite afghanistan-dem.tif afghanistan-projected.tif && gdal_translate -of GTiff -ot UInt16 -scale -31 7833 0 65535 afghanistan-projected.tif afghanistan-projected-rescaled.tif

### get min and max of tiff
    gdalinfo -mm india_dem_zoom8_wider-projected.tif

### polygonize
    gdal_polygonize.py /Users/zachlevitt/Documents/gis/DEM_HILLSHADE_CONUS/elevation_90m_usa_smoothed10_hs.tif /Users/zachlevitt/Documents/gis/DEM_HILLSHADE_CONUS/elevation_90m_usa_smoothed10_hs_vector.shp -b 1 -f "ESRI Shapefile" elevation_90m_usa_smoothed10_hs_vector value

### convert PNG to TIF with coords
    gdal_translate -of GTiff -a_srs '+proj=aea +lat_0=33.790633 +lon_0=67.6757813 +lat_1=28.9919149 +lat_2=38.5893511 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs +type=crs' -a_ullr  (UPPER LEFT) -1160186.438 746557.603  (UPPER RIGHT ORDER FLIPPED) 927280.328 -753678.566 afghanistan-hillshade-render-dark-ps-hazy.png afgh-hillshade-hazyrender.tif

### reproject raster 
    gdalwarp -t_srs 'PROJ STRING' -overwrite INPUT.tif OUTPUT.tif

### antimeridian netcdf fix
    gdalwarp -t_srs EPSG:4326 -r bilinear -of GTIFF netcdf:INPUT.nc OUTPUT.tif
    gdal_translate -a_srs EPSG:4326 -a_ullr -0.1250000 90.1250000 359.875 -90.125 -of VRT OUTPUT.tif ANOM_OUTPUT.vrt
    gdalwarp -t_srs WGS84 ANOM_OUTPUT.vrt OUTPUT_ALIGNED.tif -wo SOURCE_EXTRA=1000 -te -180.125 -90.125 180.875 90.125

### rescale raster to 16 bit unsigned integers
    gdal_translate -of GTiff -ot Byte -scale 1493 3336 0 65535 nm-projected.tif nm-projected-rescaled.tif

### get GDAL set up: 
    echo 'export PATH=/Library/Frameworks/GDAL.framework/Programs:$PATH' >> ~/.bash_profile<br>
    source ~/.bash_profile

### HILLSHADE
    gdaldem hillshade /Users/zachlevitt/Documents/opinion/afghanistan/afg-dem-all-resampled_blur10.tif 
/private/var/folders/1v/_ls_rj6d28b2y0k_mrxy58vh0000gp/T/processing_gORhNr/d2958fa45df24166864baaed7958f19d/OUTPUT.tif -of GTiff -b 1 -z 1.0 -s 1.0 -az 315.0 -alt 45.0

### get certain bands
    gdal_calc.py -A 2001_NLCD_Developed_Classes_Mercator.tif --outfile=2001_NLCD_Developed_Classes_Only_Mercator.tif --calc="A*logical_and(A>20,A<25)"

### Reclassify
    gdal_calc.py -A 2001_NLCD_Developed_Classes_Only_Mercator.tif --calc="(A==21)*1 + (A==22)*2 + (A==23)*3 +(A==24)*4" --outfile 2001_NLCD_Developed_Classes_Only_Mercator_Reclassified_1_4.tif

### output as mbtiles and create tiles
    gdal_translate combined_rendered.tif NLCD_urban_01_19_combined_rendered_v3.mbtiles -of MBTILES && gdaladdo -r nearest NLCD_urban_01_19_combined_rendered_v3.mbtiles 2 4 8 16

### upload to mapbox
    node mb-upload.js 'urb_01_19_combined' 'NLCD_urban_01_19_combined_rendered_v3.mbtiles' 'Urban 2001-2019 Combined'

### cropping
    gdalwarp -t_srs "EPSG:3857" -te_srs "EPSG:4326" -te -99.810246 29.378322 -94.712825 33.748783 -co COMPRESS=LZW -overwrite 2001_NLCD_Developed_Classes_Only_Mercator.tif  2001_NLCD_Developed_Classes_Only_Mercator_TXCrop.tif

### export one band
    gdal_translate -b 76 hrrr.t22z.wrfsfcf00.grib2 hrrr.t22z.wrfsfcf00.tif

### convert tiff to ASCII
    gdal_translate  -of AAIGrid [INPUT_FILENAME].tif [OUTPUT_FILENAME].asc

### resample tif 
    gdalwarp -tr 0.02 0.02 -r bilinear [INPUT_FILENAME].tif [OUTPUT_FILENAME].tif

### Merge rasters 
    gdalwarp DEM_USA/USA-A1-ShadedRelief-90M-6landforms-40details-PROJECTED4326.tif DEM_USA/USA-B1-ShadedRelief-90M-6landforms-40details-PROJECTED4326.tif DEM_USA/USA-MERGED-ShadedRelief-90M-6landforms-40details.tif

### Crop raster to shapefile
    gdalwarp -cutline DEM_USA/north_america_USAALBERS.shp GEBCO_18_Nov_2021_cc97cbd5e04b/animation_dem_gebco_landforms6_detail0-reprojected.tif GEBCO_18_Nov_2021_cc97cbd5e04b/animation_dem_gebco_landforms6_detail0_cropped.tif      

### remove null values in raster
    use r.null in GRASS in qgis


### untested from Tim Wallace: get OSM data for raster boundary
### Make bounding box geojson for clipping 
   tif_name="${1%.tif}"
   gdaltindex $tif_name".geojson" $1

### Get projection from tif 
   tif_proj=$(gdalinfo -proj4 $1 | sed -n '/proj=/,/Origin/p' | awk -F'Origin' '{print $1}'); echo Image projection: $tif_proj

### Get latlon bbox for OSM query
   mapshaper -i $tif_name".geojson" -proj from="$tif_proj" "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs" -o "wgs_"$tif_name".geojson" 
latlonbounds=$(mapshaper -i "wgs_"$tif_name".geojson" -rectangle -info 2>&1 | awk 'NR==7' | awk -F'   ' '{print $2}')
echo LatLon Bounds: $latlonbounds

### Query OSM for that area
   curl --location --globoff  "http://www.overpass-api.de/api/xapi?way[building=*][bbox="$latlonbounds"]" -o "buildings"_$tif_name".osm"
   curl --location --globoff  "http://www.overpass-api.de/api/xapi?way[highway=*][bbox="$latlonbounds"]" -o "roads_"$tif_name".osm"

### Convert all road lines from the .osm file 
   ogr2ogr -f "ESRI Shapefile" $tif_name"_roads.shp" "roads_"$tif_name".osm" -skipfailures -sql "SELECT * FROM lines"

### Clip. This assumes the projection of the tif is webmercator. Change the -proj flag if not.
   mapshaper-xl -i $tif_name"_roads.shp" encoding=UTF-8 -proj "$tif_proj" -clip $tif_name.geojson -o $tif_name"_roads.shp" force 

### Convert all polygon buildings from the .osm file 
   ogr2ogr -f "ESRI Shapefile" $tif_name"_buildings.shp" "buildings"_$tif_name".osm" -skipfailures -sql "SELECT * FROM multipolygons"

### Clip. This assumes the projection of the tif is webmercator. Change the -proj flag if not.
   mapshaper-xl -i $tif_name"_buildings.shp" encoding=UTF-8 -proj "$tif_proj" -clip $tif_name.geojson -o $tif_name"_buildings.shp" force 

