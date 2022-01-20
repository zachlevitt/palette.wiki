### Point CSV to shp
    mapshaper input.csv -points x=[LAT FIELD] y=[LON FIELD] -o format=shapefile [OUTPUT]

__source: Dylan Moriarty's [cookbook](https://github.com/DylanMoriarty/cookbook/wiki/General-Recipes)__

### Read a Shapefile, simplify using Douglas-Peucker, output as GeoJSON
    mapshaper provinces.shp -simplify dp 20% -o format=geojson out.json