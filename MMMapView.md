# MMMapView

```obj-c
@property(retain) id<MMMapViewDelegate> mapViewDelegate;
```

***

```obj-c
- (MMMapView *)initMapWithKey:(NSString *)accessKey;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Initializes a `MMMapView` object with Longdo Map API Key.

__Parameters__

* __accessKey__ Longdo Map API Key.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MMMapView object.

***

```obj-c
- (MMMapView *)initMap; // without key, you need your own map server  /** Close the map to release memory.
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Initializes a `MMMapView` object "without" API Key.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MMMapView object.

__Warning__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;layer name from SDK will not work, you must use custom map server.

***

```obj-c
- (void)setMaxZoom:(int)zoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set max zoom level for the map.

__Parameters__

* __zoom__ new map max zoom level [1-20].

***

```obj-c
- (void)setMinZoom:(int)zoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set min zoom level for the map.

__Parameters__

* __zoom__ new map min zoom level [1-20].

***

```obj-c
- (void)setMapBackgroundColor:(UIColor *)color;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map background color of the mapin no tile area.

__Parameters__

* __color__ Color of map background.

***

```obj-c
- (void)enablePan:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable or disable pan to move action on map

__Parameters__

* __isEnable__ enable or disable.

***

```obj-c
- (void)enablePinch:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable or disable pinch to zoom action on map

__Parameters__

* __isEnable__ enable or disable.

***

```obj-c
- (void)enableTilt:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable or disable tilt action on map

__Parameters__

* __isEnable__ enable or disable.

***

```obj-c
- (void)enableRotate:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable or disable rotate action on map

__Parameters__

* __isEnable__ enable or disable.

***

```obj-c
- (void)enableCenterZooming:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable or disable conter pinching zooming on map, if enable pinch zoom will keep map current center only zoom change.

__Parameters__

* __isEnable__ enable or disable.

***

```obj-c
- (void)enableCrossMark:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Enable or disable center red mark at the center of the map

__Parameters__

* __isEnable__ enable or disable.

***

```obj-c
- (MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get map current location.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;map current location.

***

```obj-c
- (void)setLocation:(MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map current location without animation.

__Parameters__

* __location__ the new location of the map.

***

```obj-c
- (void)setLocation:(MMLocation)location withAnimation:(bool)isAnimate;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map current location with animation control.

__Parameters__

* __location__ the new location of the map.

* __isAnimate__ move map with animation or not.

***

```obj-c
- (int)zoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get map current zoom.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;map current zoom.

***

```obj-c
- (void)zoomIn;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Zoom in for one level with animation

***

```obj-c
- (void)zoomOut;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Zoom zoom for one level with animation

***

```obj-c
- (void)setZoom:(int)zoom; // Without animation  /** Set map zoom with animation control. @param zoom the new zoom of the map. @param isAnimate zoom map with animation or not.
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map zoom without animation.

__Parameters__

* __zoom__ the new zoom of the map.

***

```obj-c
- (float)fineZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get map current zoom in fine scale.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;map current fine zoom.

***

```obj-c
- (void)setFineZoom:(float)fineZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map fine zoom without animation.

__Parameters__

* __fineZoom__ the new fine zoom of the map.

***

```obj-c
- (CGRect)locationBoundaryForZoom:(int)zoom atCenter:(MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get map boundary for zoom at a specific location.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;regtangular of `MMLocation`

***

```obj-c
- (void)setMapBoundaryFor:(CGRect)boundary;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map boundary for a regtangular of `MMLocation`.

__Parameters__

* __boundary__ a regtangular of `MMLocation`

***

```obj-c
- (void)setBoundaryBetween:(MMLocation)location1 and:(MMLocation)location2 withExtraZoom:(int)extraZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map boundary between location1 and location2.

__Parameters__

* __location1__ location at top left.

* __location2__ location at buttom right.

* __extraZoom__ set zoom more or less than the zoom.

***

```obj-c
- (void)setBoundaryBetween:(MMLocation)location1 and:(MMLocation)location2 withCenter:(MMLocation)center andExtraZoom:(int)extraZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map boundary between location1 and location2, with fixed center.

__Parameters__

* __location1__ location at top left.

* __location2__ location at buttom right.

* __center__ location that will be set for the center of the map.

* __extraZoom__ set zoom more or less than computed zoom.

***

```obj-c
- (NSArray *)markers;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get all markers that are showing on the map.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array of `MMMarker *`.

***

```obj-c
- (void)addMarker:(MMMarker *)marker;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add a marker to the map.

__Parameters__

* __marker__ the marker to be added.

***

```obj-c
- (void)removeMarker:(MMMarker *)marker;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove a marker from the map.

__Parameters__

* __marker__ the marker to be removed.

***

```obj-c
- (void)removeMarkerByName:(NSString *)name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove marker(s) by marker's name.

__Parameters__

* __name__ the name of marker(s) to be removed.

***

```obj-c
- (void)removeAllMarkers;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove all markers from the map.

***

```obj-c
- (void)showLongdoTags:(NSArray *)longdoTags;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Show longdo tags on the map.

__Parameters__

* __array__ of `MMLongdoTag *`.

***

```obj-c
- (void)hideLongdoTags;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove longdo tags from the map.

***

```obj-c
- (MMLayer *)layerName:(NSString *)name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get layer from Longdo Map server.

__Parameters__

* __name__ see LAYER_NAME_ constraints.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;layer to use for the map.

***

```obj-c
- (MMLayer *)baseLayer;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get current base layer.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;current base layer.

***

```obj-c
- (NSArray *)overlayLayers;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get current overlay layers.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array of current overlay layers, (MMLayer *).

***

```obj-c
- (void)setBaseLayer:(MMLayer *)layer;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set base layer for map view.

__Parameters__

* __layer__ map layer to set as base layer.

***

```obj-c
- (void)addOverlayLayer:(MMLayer *)layer;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Add overlay layer to map view.

__Parameters__

* __layer__ overlay layer to be added.

***

```obj-c
- (void)removeOverlayLayer:(MMLayer *)layer;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove overlay layer from map view.

__Parameters__

* __layer__ overlay layer to be removed.

***

```obj-c
- (void)removeAllOverlayLayers;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Remove all overlay layers from map view.

***

```obj-c
- (MMScaleBar *)scaleBar;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get map scale bar.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;map scale bar object to process directly.

***

```obj-c
- (float)width;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get current map view width.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;view width.

***

```obj-c
- (float)height;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get current map view height.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;view height.

***

```obj-c
- (void)setDebugLabel:(UILabel *)label;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Display map debug on UILabel *.

__Parameters__

* __label__ to display map debug.

***