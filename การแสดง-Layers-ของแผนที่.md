จาก[ตอนที่แล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%A3%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%95%E0%B9%89%E0%B8%99%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99-Longdo-Map-SDK-%E0%B8%9A%E0%B8%99-iOS) เราสามารถแสดงผลแผนที่ได้สำเร็จมาแล้ว ต่อมาเป็นการสอนการควบคุมการแสดงผลแผนที่ด้วย Layer ต่างๆ ที่มีให้ใช้บน Longdo Map SDK for iOS
ประเภทของ Map Layer ที่ใช้แสดงผลบนแผนที่มีอยู่ 2 ประเภท ได้แก่
1. Base Layer เป็นแผนที่ด้านหลังสุด ใช้แสดงผลเป็นแผนที่หลัก
2. Overlay Layer เป็นแผนที่แสดงด้านบน วาดทับ Base Layer อีกทีหนึ่ง สามารถเพิ่ม Overlay Layer ได้ไม่จำกัดจำนวนชั้น

---
## การตั้งค่า Base Layer
เราจะมาลองตั้งค่าให้แผนที่เป็นแสดงผลภาพถ่ายดาวเทียม Thaichot กัน
หลังจากที่สั่งให้แสดงผลผมที่ ```initMapWithKey``` ไปกันแล้ว ให้เพิ่มคำสั่งนี้ลงไป

```
MMLayer *layerThaichote = [_mapView layerName:LAYER_NAME_THAICHOTE];
[_mapView setBaseLayer:layerThaichote];
```

___บรรทัดที่ 1___ เป็นการเรียกใช้งาน Layer Thaichot จาก LongdoMap SDK โดยชื่อ ```layerName:LAYER_NAME_THAICHOTE``` มาจากไฟล์ ```MMMapView.h```

___บรรทัดที่ 2___ เป็นการสั่งเซท Base Layer เป็น layerThaichote ตามที่เราต้องการ

สุดท้ายจะได้ผลลัพธ์ดังภาพ

![Screen Shot 2015-08-18 at 8.41.36 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/2b35d0a144/Screen_Shot_2015-08-18_at_8.41.36_PM.png)

[ดูตัวอย่างที่สำเร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios/commit/80254070bcd119f9dce9713dfad0a669c67d5cdc)

---
## การตั้งค่า Overlay Layer
ต่อมาเราต้องการแสดงแผนที่ถนนแบบโปร่งใสลงบนภาพถ่ายดาวเทียม สามารถทำได้โดยการใส่ชุดคำสั่งดังต่อไปนี้ลงไป ต่อจาก ```setBaseLayer```

```
MMLayer *layerPoiTransparent = [_mapView layerName:LAYER_NAME_POI_TRANSPARENT];
[_mapView addOverlayLayer:layerPoiTransparent];
```

สุดท้ายจะได้ผลลัพธ์ดังในภาพด้านล่าง

![Screen Shot 2015-08-18 at 8.41.56 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/42b257be38/Screen_Shot_2015-08-18_at_8.41.56_PM.png)

[ดูตัวอย่างที่สำเร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios/commit/1c46836152daade8945b2aade18076166ac2cd69)

---
## ตัวอย่างการแสดงแผนที่จราจร
แผนที่จราจรเป็นแผนที่ที่มีประโยชน์อย่างยิ่งสำหรับผุ้สัญจรบนท้องถนน นอกจากนั้นยังมีความพิเศษตรงที่จะมีการอัพเดทข้อมูลอยู่อย่างสม่ำเสมอ โดย Longdo Map SDK for iOS ได้จัดการการอัพเดทเหล่านั้นให้เรียบร้อยแล้ว ผู้นำไปใช้จึงไม่ต้องเป็นห่วงเรื่องความสดใหม่ของข้อมูล
การแสดงแผนที่จราจรเราจะใช้แผนที่พื้นหลังเป็นแผนที่สีเทา เพื่อให้สีท้องถนนเป็นสีขาว ให้เส้นจราจรได้แสดงผลได้อย่างสวยงาม และใช้แผนที่ด้านบนเป็นแผนที่จราจร ตัวอย่างชุดคำสั่งที่ใช้เป็นดังที่แสดงด้านล่าง

```
MMLayer *layerGray = [_mapView layerName:LAYER_NAME_GRAY];
[_mapView setBaseLayer:layerGray];
  
MMLayer *layerTraffic= [_mapView layerName:LAYER_NAME_TRAFFIC];
[_mapView addOverlayLayer:layerTraffic];
```

![Screen Shot 2015-08-18 at 8.44.00 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/4703b0f145/Screen_Shot_2015-08-18_at_8.44.00_PM.png)

[ดูตัวอย่างที่สำเร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios/commit/cc82d2f8f5d47701d7009ed680a1b55e8bc8b8ed)

---
## การลบ Overlay Layers
เมื่อนักพัฒนาต้องการลบ Overlay Layer ออกจากการแสดงผล สามารถสั่งคำสั่ง
```
[_mapView removeOverlayLayer:(MMLayer *)]
```
โดย ```(MMLayer *)``` เป็น Layer ที่ต้องการนำออก

นอกจากนั้นผู้พัฒนาสามารถลบการแสดงผลของ Overlay Layer ทั้งหมดออกไป เว้นไว้แต่ Base Layer ได้ด้วยคำสั่ง
```
[_mapView removeAllOverlayLayers];
```

---
## แบบฝึกหัดเรื่องการจัดการ Layers
ให้สร้างปุ่มขึ้นมา 3 ปุ่ม Normal Traffic และ Sattlite ดังภาพ แล้วทำให้กดปุ่มแล้วเป็นการเปลี่ยน Layers ที่ใช้แสดงผลตามชื่อของปุ่ม

![Screen Shot 2015-08-18 at 9.01.19 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/229ae64041/Screen_Shot_2015-08-18_at_9.01.19_PM.png)

[ดูเฉลย](https://github.com/MetamediaTechnology/longdo-map-demo-ios/commit/595d54bac1ac8dd8c388ce13ffdf03612919a4e3)