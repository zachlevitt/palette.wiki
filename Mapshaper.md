### Point CSV to shp
    mapshaper input.csv -points x=[LAT FIELD] y=[LON FIELD] -o format=shapefile [OUTPUT]

_source: Dylan Moriarty's_ [_cookbook_](https://github.com/DylanMoriarty/cookbook/wiki/General-Recipes)

### Simplify
Read a Shapefile, simplify using Douglas-Peucker, output as GeoJSON

    mapshaper provinces.shp -simplify dp 20% -o format=geojson out.json

### Convert shapefiles to geojson 

    mapshaper shapefiles/*.shp -o geojson/ format=geojson