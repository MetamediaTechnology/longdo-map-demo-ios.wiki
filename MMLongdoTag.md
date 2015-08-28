
```obj-c
@property(retain) NSString *name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of longdo tag to show on longdo map. e.g. hospital, hotel, temple, etc.

***

```obj-c
@property int minZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Min zoom of longdo tag to show on longdo map.

***

```obj-c
@property int maxZoom;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Max zoom of longdo tag to show on longdo map.

***

```obj-c
+ (MMLongdoTag *)tagWithName:(NSString *)name;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create a new longdo tag with name.

__Parameters__

* __name__ the name of longdo tag to show on longdo map. e.g. hospital, hotel, temple, etc.

__Return__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;longdo tag object.

***