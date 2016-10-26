```obj-c
- (void)show;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Show map scale bar.

***

```obj-c
- (void)hide;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Hide map scale bar.

***

```obj-c
- (void)setAlpha:(float)alpha;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map scale bar alpha.

__Parameters__

* __alpha__ new scale bar alpha value (0.0f - 1.0f).

***

```obj-c
- (void)animateScaleBarAlphaTo:(float)alpha withAnimationDuration:(float)second;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map scale bar alpha with animation.

__Parameters__

* __alpha__ new scale bar alpha value (0.0f - 1.0f).

* __second__ animation duration.

***

```obj-c
- (void)setColorRed:(float)red green:(float)green blue:(float)blue;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map scale bar color.

__Parameters__

* __red__ new scale bar red color (0.0f - 1.0f).

* __green__ new scale bar green color (0.0f - 1.0f).

* __blue__ new scale bar blue color (0.0f - 1.0f).

***

```obj-c
- (void)setMarginX:(int)x andY:(int)y;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map scale bar margin.

__Parameters__

* __x__ scale bar margin in x axis

* __y__ scale bar margin in y axis

***

```obj-c
- (void)setUpSideDown:(bool)isInvert;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map scale bar upside down.

__Parameters__

* __isInvert__ will scale bar upside down.

***

```obj-c
- (void)setRightToLeft:(bool)isInvert;
```

__Description__

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Set map scale bar right to left.

__Parameters__

* __isInvert__ will scale bar scale from right to left.

***