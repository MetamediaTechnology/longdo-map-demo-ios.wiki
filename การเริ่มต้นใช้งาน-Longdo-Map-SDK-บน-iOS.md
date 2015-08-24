- สร้าง Project ใหม่บนโปรแกรม XCode เลือก Single View Application

![Screen Shot 2015-08-13 at 2.08.31 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/b001e2e5f5/Screen_Shot_2015-08-13_at_2.08.31_PM.png)
___
- ตั้งค่าโปรเจกต์ตามที่ต้องการ

![Screen Shot 2015-08-13 at 2.10.57 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/13c217d57b/Screen_Shot_2015-08-13_at_2.10.57_PM.png)
___
- บันทึกโปรเจกต์บนเครื่องคอมพิวเตอร์ในตำแหน่งที่ต้องการ

![Screen Shot 2015-08-13 at 2.11.55 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/3cf18f42c8/Screen_Shot_2015-08-13_at_2.11.55_PM.png)
___
- ทำการเพิ่มไฟล์ Longdo Map SDK เข้าสู่โปรเจกต์
ผู้พัฒนาสามารถดาวน์โหลด Library ได้จาก https://github.com/MetamediaTechnology/longdo-map-sdk-ios

![Screen Shot 2015-08-13 at 2.13.30 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/6903fc0ec0/Screen_Shot_2015-08-13_at_2.13.30_PM.png)
___
- เลือก Copy items if needed

![Screen Shot 2015-08-13 at 2.14.09 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/7697e7b00d/Screen_Shot_2015-08-13_at_2.14.09_PM.png)
___
- จัดกลุ่มไฟล์ที่นำเข้ามาใหม่ให้สวยงาม

![Screen Shot 2015-08-13 at 2.15.12 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/665ca89d26/Screen_Shot_2015-08-13_at_2.15.12_PM.png)

___
- ทำการเพิ่ม Libraries ที่จำเป็นต้องใช้ โดยเลือกที่ Project => Build Phases => Link Binary With Libraries แล้วเพิ่ม __OpenGLES.framework__ และ __QuartzCore.framework__

![Screen Shot 2015-08-13 at 2.17.59 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/38117b8e6b/Screen_Shot_2015-08-13_at_2.17.59_PM.png)

___
- ไปที่ Build Settings แล้วค้นหาคำว่า Other Linker Flags แล้วเพิ่ม __-add_load__ ลงไป

![Screen Shot 2015-08-13 at 2.18.51 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/0e1c837ff6/Screen_Shot_2015-08-13_at_2.18.51_PM.png)

___
- ไปที่ __ViewController.h__ 
  - import ```MMMapView.h```
  - implement ```MMMapViewDelegate``` 
  - สร้างตัวแปร ```IBOutlot MMMapView *_mapView;```

![Screen Shot 2015-08-13 at 2.19.50 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/ea98114933/Screen_Shot_2015-08-13_at_2.19.50_PM.png)

___
- เปิดไฟล์ __MMMapViewDelegate.h__ จาก LongdoMapSDK แล้วคัดลอก methods ทั้งหมดมาไว้ใน __ViewController.m__

![Screen Shot 2015-08-13 at 2.20.15 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/c8bea35df3/Screen_Shot_2015-08-13_at_2.20.15_PM.png)

___
- ไปที่ __Main.storyboard__ เพื่อสร้าง View สำหรับแสดงผลแผนที่

![Screen Shot 2015-08-13 at 2.32.58 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/7287118a4b/Screen_Shot_2015-08-13_at_2.32.58_PM.png)

___
- เลือกที่ View ที่จะใช้ในการแสดงแผนที่ แล้วไปที่ __indentity inspector__ (ปุ่มที่ 3 ของแถบด้านขวา) เลือก Class เป็น __MMMapView__

![Screen Shot 2015-08-13 at 2.33.28 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/19a5b3956d/Screen_Shot_2015-08-13_at_2.33.28_PM.png)

___
- ไปที่ __Connection Inspector__ (ปุ่มสุดท้ายของแถบด้านขวา)แล้ว ลากเม้าจากวงกลมของ __New Referencing Output__ ไปที่ __View Controller__ ทางด้านซ้าย แล้วปล่อยเม้า จากนั้นเลือก __ _mapView__

![Screen Shot 2015-08-13 at 2.34.39 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/912e824055/Screen_Shot_2015-08-13_at_2.34.39_PM.png)

![Screen Shot 2015-08-13 at 2.34.47 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/7759bbbaa9/Screen_Shot_2015-08-13_at_2.34.47_PM.png)

___
- จะได้ผลลัพธ์แบบในภาพ
 
![Screen Shot 2015-08-13 at 5.03.35 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/cc8e1c8bc9/Screen_Shot_2015-08-13_at_5.03.35_PM.png)

___
- ไปที่ ViewController.m แล้วเพิ่มคำสั่งต่อไปนี้ลงในส่วนของ ```viewDidLoad```

```
  _mapView.mapViewDelegate = self;
  [_mapView initMapWithKey:@"LONGDO_MAP_DEMO_API_KEY"];
 ```
 โดยที่ LONGDO_MAP_DEMO_API_KEY คือ API Key ที่ได้รับมาจาก [เว็บไซต์ Longdo Map](https://github.com/MetamediaTechnology/longdo-map-demo-ios/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%82%E0%B8%AD-API-Key-%E0%B8%AA%E0%B8%B3%E0%B8%AB%E0%B8%A3%E0%B8%B1%E0%B8%9A%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99-Longdo-Map)
 
![Screen Shot 2015-08-13 at 2.36.36 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/add40398c2/Screen_Shot_2015-08-13_at_2.36.36_PM.png)

___
- รัน Application (⌘+R) จะได้แผนที่ ใช้งานได้ดังภาพ

![Screen Shot 2015-08-13 at 2.36.55 PM](http://git.longdo.com/uploads/kriangkrai/longdo-map-demo-ios/e19188678f/Screen_Shot_2015-08-13_at_2.36.55_PM.png)

[ดูตัวอย่างโปรแกรมที่เสร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios/commit/467b541d3889d67ffd2873bca87202b2f6fce779)