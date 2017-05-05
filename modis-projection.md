MODIS (or Moderate Resolution Imaging Spectroradiometer)

# Links
- https://github.com/geometalab/pyGeoTile
- https://github.com/jswhit/pyproj

## Map (long, lat) => tiles (wgs84/epsg:4326)

![Montenegro in EPSG4326](https://gibs.earthdata.nasa.gov/wmts/epsg4326/best/MODIS_Terra_CorrectedReflectance_TrueColor/default/2017-04-01/250m/7/21/88.jpg)

![Montenegro in EPSG3857](https://gibs.earthdata.nasa.gov/wmts/epsg3857/best/MODIS_Terra_CorrectedReflectance_TrueColor/default/2017-04-01/GoogleMapsCompatible_Level9/7/47/70.jpg)

Tile: (long=?, lat=?) => (x=44, y=10, z=6)
'lat': 42.430794, 'long': 18.69983

## Map tile (wgs84/epsg:4326) => (long, lat)

## Map (long, lat) => tile (Web Mercator - EPSG:3857) => (long, lat)
http://wiki.openstreetmap.org/wiki/Slippy_map_tilenames#Lon..2Flat._to_tile_numbers_2