```obj-c
@property(retain) NSString *name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of layer

***

```obj-c
@property(retain) NSString *url;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;URL of layer

***

```obj-c
@property(retain) NSString *key;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;API Key to request layer

***

```obj-c
@property(retain) NSString *format;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formate of tile URL

***

```obj-c
@property(retain) NSString *srs;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SRS for tile calculation, see JROJECTION_*

***

```obj-c
@property int type;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type of layer, see LAYER_TYPE_*

***

```obj-c
@property float opacity;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Opacity of tile of this layer.

***

```obj-c
@property int weight;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Weight of this layer, higher weight will draw under the lighter weight.

***

```obj-c
@property int minZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Min zoom of this layer to display.

***

```obj-c
@property int maxZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Max zoom of this layer to display.

***

```obj-c
@property int maxAge;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Maximum tile age of the layer.

***

```obj-c
@property(retain) NSString *transparent;
```

***

```obj-c
@property(retain) NSString *styles;
```

***

```obj-c
@property(retain) NSString *extraQuery;
```

***

```obj-c
@property int refresh;
```

***

```obj-c
+ (MMLayer *)layerWithUrl:(NSString *)url andType:(int)type;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create a new custom layer.

__Parameters__

* __url__ the url of new layer

* __type__ the type of new layer, see LAYER_TYPE_*

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;new layer

***
