# Mapshaper
## Point CSV to shp

`mapshaper input.csv -points x=[LAT FIELD] y=[LON FIELD] -o format=shapefile [OUTPUT]`

source: Dylan Moriarty's [cookbook](https://github.com/DylanMoriarty/cookbook/wiki/General-Recipes)

# GDAL

### get GDAL set up: 
`echo 'export PATH=/Library/Frameworks/GDAL.framework/Programs:$PATH' >> ~/.bash_profile
source ~/.bash_profile`

### get certain bands
`gdal_calc.py -A 2001_NLCD_Developed_Classes_Mercator.tif --outfile=2001_NLCD_Developed_Classes_Only_Mercator.tif --calc="A*logical_and(A>20,A<25)"`

### Reclassify
`gdal_calc.py -A 2001_NLCD_Developed_Classes_Only_Mercator.tif --calc="(A==21)*1 + (A==22)*2 + (A==23)*3 +(A==24)*4" --outfile 2001_NLCD_Developed_Classes_Only_Mercator_Reclassified_1_4.tif`

### output as mbtiles and create tiles
`gdal_translate combined_rendered.tif NLCD_urban_01_19_combined_rendered_v3.mbtiles -of MBTILES && gdaladdo -r nearest NLCD_urban_01_19_combined_rendered_v3.mbtiles 2 4 8 16`

### upload to mapbox
`node mb-upload.js 'urb_01_19_combined' 'NLCD_urban_01_19_combined_rendered_v3.mbtiles' 'Urban 2001-2019 Combined'`

### cropping
`gdalwarp -t_srs "EPSG:3857" -te_srs "EPSG:4326" -te -99.810246 29.378322 -94.712825 33.748783 -co COMPRESS=LZW -overwrite 2001_NLCD_Developed_Classes_Only_Mercator.tif  2001_NLCD_Developed_Classes_Only_Mercator_TXCrop.tif`

### export one band
`gdal_translate -b 76 hrrr.t22z.wrfsfcf00.grib2 hrrr.t22z.wrfsfcf00.tif`

### convert tiff to ASCII
`gdal_translate  -of AAIGrid resampled_gebco_europe.tif resampled_gebco_europe.asc`

### resample tif 
`gdalwarp -tr 0.02 0.02 -r bilinear gebco_2021_n72.12088330932687_s30.155564873674905_w-19.956144380469624_e35.605179424536516.tif resampled_gebco_eAsia.tif`