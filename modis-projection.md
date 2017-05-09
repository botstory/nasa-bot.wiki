MODIS (or Moderate Resolution Imaging Spectroradiometer)

# Links
- https://github.com/geometalab/pyGeoTile
- https://github.com/jswhit/pyproj
- http://www.movable-type.co.uk/scripts/latlong-os-gridref.html Convert between Latitude/Longitude & OS National Grid References - Example in js

## Map (long, lat, zoom) => tiles (wgs84/epsg:4326) => (long, lat, zoom)
- [World Geodetic System (WGS)](https://en.wikipedia.org/wiki/World_Geodetic_System)
- EPSG (European Petroleum Survey Group)
- epsg:4326 == wgs84

![Montenegro in EPSG4326](https://gibs.earthdata.nasa.gov/wmts/epsg4326/best/MODIS_Terra_CorrectedReflectance_TrueColor/default/2017-04-01/250m/7/21/88.jpg)

- you can't just simple use WGS 84 formula [explanation](https://github.com/nasa-gibs/onearth/issues/53#issuecomment-300170651):

```python
row = int((90 - lat) / 288 * 2 ** zoom)
col = int((180 + lon) / 288 * 2 ** zoom)
```

## Map (long, lat, zoom) => tile (Web Mercator - EPSG:3857) => (long, lat, zoom)
http://wiki.openstreetmap.org/wiki/Slippy_map_tilenames#Lon..2Flat._to_tile_numbers_2

![Montenegro in EPSG3857](https://gibs.earthdata.nasa.gov/wmts/epsg3857/best/MODIS_Terra_CorrectedReflectance_TrueColor/default/2017-04-01/GoogleMapsCompatible_Level9/7/47/70.jpg)

## Map tile_x, tile_y, tile_pixel_x, tile_pixel_y, zoom => lat, long

### WGS84 (EPSG:4326)
### Mercator (EPSG:3857)
- https://developers.google.com/maps/documentation/javascript/examples/map-coordinates

## Unofficial API
One of winner of Space Apps Challenge 2017 [SmokeAlert](https://github.com/NetBUG/smokealert) uses unofficial API:

```
https://gibs.earthdata.nasa.gov/image-download?TIME=%DATE%&extent=%COORD%&epsg=4326&layers=%LAYERS%&opacities=1,1&worldfile='+('false' if bTiff else 'true')+'&format=image/geotiff&width=%W%&height=%H%
```

NASA team [doesn't bother](https://github.com/nasa-gibs/onearth/issues/53#issuecomment-300170651) it.