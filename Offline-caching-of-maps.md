## Cached tile provider

### Possible tile providers that allow caching

#### Open Street Maps

Access below zoom level 17 not allowed, see

http://wiki.openstreetmap.org/wiki/Tile_usage_policy#Bulk_Downloading

#### Google Maps

Not allowed, see 10.1.3(b) at

https://developers.google.com/maps/terms

### Implemented cached tile provider

The implemented tile provider (https://gist.github.com/mannaz/2c7fd932def8c397cedc) pulls tiles from Open Street Maps and stores them in cache on disk and in memory. A maximum zoom level of 17 has been set in the app.

### Revert to Google Maps tile provider

To revert back to using Google Maps, remove/comment out the following in MapsActivity:

In onCreate():

    // add our cached tile provider to map
        mapFragment.getMap().setMapType(GoogleMap.MAP_TYPE_NONE);
        tileOverlayOptions = new CachingUrlTileProvider(this, 256, 256) {
            @Override
            public String getTileUrl(int x, int y, int z) {
                if (z > maxZoom) return null;
                return String.format("https://a.tile.openstreetmap.org/%3$s/%1$s/%2$s.png",x,y,z);
            }
        }.createTileOverlayOptions();

In onMapReady():

    googleMap.setOnCameraChangeListener(new GoogleMap.OnCameraChangeListener() {
            @Override
            public void onCameraChange(CameraPosition cameraPosition) {
                if (cameraPosition.zoom > maxZoom)
                    googleMap.animateCamera(CameraUpdateFactory.zoomTo(maxZoom));
            }
        });

In onResume() and onMapReady():

    googleMap.addTileOverlay(tileOverlayOptions);

#### Max zoom level

The Google Maps API V2 does not allow to set minimum/maximum zoom levels:

https://code.google.com/p/gmaps-api-issues/issues/detail?id=4663

To circumvent this, a "hack" has been implemented that zooms out if the user tries to zoom in beyond maxZoom, instead of showing blank tiles.