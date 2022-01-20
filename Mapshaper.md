

### Read a Shapefile, simplify using Douglas-Peucker, output as GeoJSON
    mapshaper provinces.shp -simplify dp 20% -o format=geojson out.json