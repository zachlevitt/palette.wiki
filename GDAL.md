### prepare raster for blender
    gdalwarp -t_srs '+proj=aea +lat_0=33.790633 +lon_0=67.6757813 +lat_1=28.9919149 +lat_2=38.5893511 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs +type=crs' -overwrite afghanistan-dem.tif afghanistan-projected.tif && gdal_translate -of GTiff -ot UInt16 -scale -31 7833 0 65535 afghanistan-projected.tif afghanistan-projected-rescaled.tif

### convert PNG to TIF with coords
    gdal_translate -of GTiff -a_srs '+proj=aea +lat_0=33.790633 +lon_0=67.6757813 +lat_1=28.9919149 +lat_2=38.5893511 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs +type=crs' -a_ullr  (UPPER LEFT) -1160186.438 746557.603  (UPPER RIGHT ORDER FLIPPED) 927280.328 -753678.566 afghanistan-hillshade-render-dark-ps-hazy.png afgh-hillshade-hazyrender.tif

### reproject raster 
    gdalwarp -t_srs 'PROJ STRING' -overwrite INPUT.tif OUTPUT.tif

### rescale raster to 16 bit unsigned integers
    gdal_translate -of GTiff -ot Byte -scale 1493 3336 0 65535 nm-projected.tif nm-projected-rescaled.tif

### get GDAL set up: 
    echo 'export PATH=/Library/Frameworks/GDAL.framework/Programs:$PATH' >> ~/.bash_profile<br>
    source ~/.bash_profile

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
