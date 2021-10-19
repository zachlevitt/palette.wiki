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