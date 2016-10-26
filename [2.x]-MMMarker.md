```obj-c
+ (MMMarker *)markerWithImage:(UIImage *)image andLocation:(MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create a new marker from UIImage.

__Parameters__

* __image__ the image to use with marker.

* __location__ the location to set marker on the map view.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker a new marker.

__Warning__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker must be created on the main thread.

***

```obj-c
+ (MMMarker *)markerWithImageUrl:(NSString *)url andLocation:(MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create a new marker from a URL of image.

__Parameters__

* __url__ the URL of the image to use with marker.

* __location__ the location to set marker on the map view.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker a new marker.

__Warning__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker must be created on the main thread, use this function may cause lag during marker download at the first time.

***

```obj-c
- (NSString *)name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker name.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker name.

***

```obj-c
- (UIImage *)image;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker image.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker image.

***

```obj-c
- (MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker location.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker location.

***

```obj-c
- (CGPoint)offset;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker offset.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker offset.

***

```obj-c
- (int)weight;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker weight.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker weight.

***

```obj-c
- (NSDictionary *)data;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker data.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker data.

***

```obj-c
- (int)minZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker min zoom.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker min zoom.

***

```obj-c
- (int)maxZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get marker max zoom.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;marker max zoom.

***

```obj-c
- (bool)isClickable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get is marker clickable.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;is marker clickable.

***

```obj-c
- (bool)isPersistent;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get is marker persistent. Persistent markers will not be removed via remove all markers function.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;is marker persistent.

***

```obj-c
- (MMMarker *)setName:(NSString *)name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker name.

__Parameters__

* __name__ marker name.

***

```obj-c
- (MMMarker *)setImage:(UIImage *)image;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker image.

__Parameters__

* __image__ marker image.

***

```obj-c
- (MMMarker *)setLocation:(MMLocation)location;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker location.

__Parameters__

* __location__ marker location.

***

```obj-c
- (MMMarker *)setOffset:(CGPoint)offset;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker offset.
Marker offset scale in marker width and height ratio.
(0.0f, 0.0f) is the center of the marker.
x will shift marker to the right.
y will shift marker down.

__Parameters__

* __location__ marker offset.

***

```obj-c
- (MMMarker *)setWeight:(int)weight;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker weight.

__Parameters__

* __weight__ marker weight.

***

```obj-c
- (MMMarker *)setData:(NSDictionary *)data;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker data.
Developer can add a NSDictionary object to the marker to save some data.

__Parameters__

* __data__ marker data.

***

```obj-c
- (MMMarker *)setMinZoom:(int)minZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker min zoom. The marker will not show map current zoom is less than min zoom.

__Parameters__

* __minZoom__ marker min zoom.

***

```obj-c
- (MMMarker *)setMaxZoom:(int)maxZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker max zoom. The marker will not show map current zoom is more than min zoom.

__Parameters__

* __minZoom__ marker max zoom.

***

```obj-c
- (MMMarker *)setIsClickable:(bool)isClickable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker clickable.
If marker is clickable, when user click, it will call delegate function `clickOnMarker`.

__Parameters__

* __isClickable__ is marker clickable.

***

```obj-c
- (MMMarker *)setIsPersistent:(bool)isPersistent;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker persistent.
If a marker is persistent, it will not be removed by `removeAllMarkers`.

__Parameters__

* __isPersistent__ is marker persistent.

***

```obj-c
- (MMMarker *)effectFadeIn:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker effect fade in.
When marker is created, it will fade in from alpha 0.f.

__Parameters__

* __isEnable__ marker will fade in.

***

```obj-c
- (MMMarker *)effectFadeInWithDuration:(float)second;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker fade in duration.

__Parameters__

* __second__ marker fade in duration.

***

```obj-c
- (MMMarker *)effectDrop:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker effect drop.
When marker is created, it will drop from some top distance.

__Parameters__

* __isEnable__ marker will drop.

***

```obj-c
- (MMMarker *)effectDropDuration:(float)second;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker drop duration.

__Parameters__

* __second__ marker drop duration.

***

```obj-c
- (MMMarker *)effectScaleUp:(bool)isEnable;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker effect scale up.
When marker is created, it will scale up from small size.

__Parameters__

* __isEnable__ marker will scale up.

***

```obj-c
- (MMMarker *)effectScaleUpDuration:(float)second;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set marker scale up duration.

__Parameters__

* __second__ marker scale up duration.

***