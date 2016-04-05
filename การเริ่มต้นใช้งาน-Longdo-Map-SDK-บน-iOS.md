- สร้าง Project ใหม่บนโปรแกรม XCode เลือก Single View Application

![Screen Shot 2015-08-13 at 2.08.31 PM](https://webdev.longdo.com/~kamonpop/github_host/how1.png)
___
- ตั้งค่าโปรเจกต์ตามที่ต้องการ

![Screen Shot 2015-08-13 at 2.10.57 PM](https://webdev.longdo.com/~kamonpop/github_host/how2.png)
___
- บันทึกโปรเจกต์บนเครื่องคอมพิวเตอร์ในตำแหน่งที่ต้องการ

![Screen Shot 2015-08-13 at 2.11.55 PM](https://www.spicydog.org/ftp/dropzone/Screen%20Shot%202015-08-13%20at%202.10.57%20PM.png)
___
- ทำการเพิ่มไฟล์ Longdo Map SDK เข้าสู่โปรเจกต์
ผู้พัฒนาสามารถดาวน์โหลด Library ได้จาก https://github.com/MetamediaTechnology/longdo-map-sdk-ios
- เลือก Copy items if needed

![Screen Shot 2015-08-13 at 2.14.09 PM](https://webdev.longdo.com/~kamonpop/github_host/how4.png)

___
- ทำการเพิ่ม Libraries ที่จำเป็นต้องใช้ โดยเลือกที่ Project => Build Phases => Link Binary With Libraries แล้วเพิ่ม __OpenGLES.framework__ และ __QuartzCore.framework__

![Screen Shot 2015-08-13 at 2.17.59 PM](https://webdev.longdo.com/~kamonpop/github_host/how5.png)
___
- ไปที่ Build Settings แล้วค้นหาคำว่า Other Linker Flags แล้วเพิ่ม __-add_load__ ลงไป

![Screen Shot 2015-08-13 at 2.18.51 PM](https://webdev.longdo.com/~kamonpop/github_host/how6.png)

___
- ไปที่ __ViewController.h__ 
  - import ```MMMapView.h```
  - implement ```MMMapViewDelegate``` 
  - สร้างตัวแปร ```IBOutlot MMMapView *_mapView;```

    #import "MMMapView.h"
    
    @interface ViewController : UIViewController <MMMapViewDelegate> {
      
      IBOutlet MMMapView *_mapView;
      
    }

___
- เปิดไฟล์ __MMMapViewDelegate.h__ จาก LongdoMapSDK แล้วคัดลอก methods ทั้งหมดมาไว้ใน __ViewController.m__

    // Map Status
    - (void)mapView:(MMMapView *)mapView mapStatus:(int)status {      
    }
    - (void)mapView:(MMMapView *)mapView mapState:(MMMapState)mapState {
    }

    // Click
    - (void)mapView:(MMMapView *)mapView clickOnMarker:(MMMarker *)marker {
      [_mapView removeMarker:marker];
    }
    - (void)mapView:(MMMapView *)mapView clickOnLongdoTag:(NSDictionary *)data {      
    }
    - (void)mapView:(MMMapView *)mapView clickedAtLocation:(MMLocation)location {
      [self addUrlMarkerAtLocation:location];
    }

    // Long Click
    - (void)mapView:(MMMapView *)mapView
    longClickStartAtLocation:(MMLocation)location {      
    }
    - (void)mapView:(MMMapView *)mapView
    longClickFinishAtLocation:(MMLocation)location {      
    }

    // Zooming
    - (void)mapView:(MMMapView *)mapView startZoomFrom:(int)zoom {      
    }
    - (void)mapView:(MMMapView *)mapView finishZoomTo:(int)zoom {
    }

    // Moving
    - (void)mapView:(MMMapView *)mapView startMovingFrom:(MMLocation)location {     
    }
    - (void)mapView:(MMMapView *)mapView finishMovingTo:(MMLocation)location {      
    }

    // User Action
    - (void)onUserPanning:(MMMapView *)mapView {      
    }
    - (void)onUserZooming:(MMMapView *)mapView {      
    }

___
- ไปที่ __Main.storyboard__ เพื่อสร้าง View สำหรับแสดงผลแผนที่

![Screen Shot 2015-08-13 at 2.32.58 PM](https://webdev.longdo.com/~kamonpop/github_host/how7.png)

___
- เลือกที่ View ที่จะใช้ในการแสดงแผนที่ แล้วไปที่ __indentity inspector__ (ปุ่มที่ 3 ของแถบด้านขวา) เลือก Class เป็น __MMMapView__

![Screen Shot 2015-08-13 at 2.33.28 PM](https://webdev.longdo.com/~kamonpop/github_host/how8.png)

___
- ไปที่ __Connection Inspector__ (ปุ่มสุดท้ายของแถบด้านขวา)แล้ว ลากเม้าจากวงกลมของ __New Referencing Output__ ไปที่ __View Controller__ ทางด้านซ้าย แล้วปล่อยเม้า จากนั้นเลือก __ _mapView__

![Screen Shot 2015-08-13 at 2.34.39 PM](https://webdev.longdo.com/~kamonpop/github_host/how9.png)

___
- ไปที่ ViewController.m แล้วเพิ่มคำสั่งต่อไปนี้ลงในส่วนของ ```viewDidLoad```

```
  _mapView.mapViewDelegate = self;
  [_mapView initMapWithKey:@"LONGDO_MAP_DEMO_API_KEY"];
 ```
 โดยที่ LONGDO_MAP_DEMO_API_KEY คือ API Key ที่ได้รับมาจาก [เว็บไซต์ Longdo Map](https://github.com/MetamediaTechnology/longdo-map-demo-ios/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%82%E0%B8%AD-API-Key-%E0%B8%AA%E0%B8%B3%E0%B8%AB%E0%B8%A3%E0%B8%B1%E0%B8%9A%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99-Longdo-Map)
 
![Screen Shot 2015-08-13 at 2.36.36 PM](https://webdev.longdo.com/~kamonpop/github_host/apikey.png)

___
- รัน Application (⌘+R) จะได้แผนที่ ใช้งานได้ดังภาพ

![Screen Shot 2015-08-13 at 2.36.55 PM](https://webdev.longdo.com/~kamonpop/github_host/traffic_layer.png)

[ดูตัวอย่างโปรแกรมที่เสร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios/commit/467b541d3889d67ffd2873bca87202b2f6fce779)