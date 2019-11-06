1. สร้าง Project ใหม่บนโปรแกรม XCode เลือก Single View Application

    ![](https://usermap.longdo.com/ipao/github_host/how1.png)


2. ตั้งค่าโปรเจกต์ตามที่ต้องการ

    ![](https://usermap.longdo.com/ipao/github_host/how3_2.png)

    - บันทึกโปรเจกต์บนเครื่องคอมพิวเตอร์ในตำแหน่งที่ต้องการ


3. **กรณีเพิ่มด้วย CocoaPods**
    - เพิ่ม `pod 'LongdoMapSDK'` ในไฟล์ Podfile
    - สั่ง `pod install` บน terminal ในตำแหน่งของโปรเจกต์

   **กรณีเพิ่มไฟล์ด้วยตนเอง**
    - ทำการเพิ่มไฟล์ Longdo Map SDK เข้าสู่โปรเจกต์ ผู้พัฒนาสามารถดาวน์โหลด Library ได้จาก https://github.com/MetamediaTechnology/longdo-map-sdk-ios/releases
    - แตกไฟล์ LongdoMapSDK.xcframework.zip (Xcode 11 ขึ้นไป) หรือ LongdoMapSDK.framework.zip (Xcode 10 หรือต่ำกว่า)
    - เลือก Copy items if needed

    ![](https://usermap.longdo.com/ipao/github_host/how3_3.png)
    ![](https://usermap.longdo.com/ipao/github_host/how3_4.png)


4. เพิ่ม Script (สำหรับกรณีเพิ่มไฟล์ด้วยตนเองเท่านั้นและใช้ Xcode 10 หรือต่ำกว่า)
    - ติดตั้ง [Carthage.pkg](https://github.com/Carthage/Carthage/releases)
    - ไปที่แท็บ Build Phases ใน Project Settings คลิกที่ปุ่ม + ด้านบนซ้าย เลือก New Run Script Phase
    - เพิ่มคำสั่ง ```/usr/local/bin/carthage copy-frameworks``` ในหัวข้อ Run Script ที่เพิ่มมา
    - เพิ่ม ```$(SRCROOT)/LongdoMapSDK.framework``` ใน Input Files ด้านล่าง

    ![Screen Shot 2015-08-13 at 2.17.59 PM](https://usermap.longdo.com/ipao/github_host/how5.png)
   
   กรณีเพิ่มไฟล์ด้วยตนเองเท่านั้นและใช้ Xcode 11 ขึ้นไป
    - ไปที่แท็บ General ใน Project Settings ในส่วน Frameworks, Libraries and Embedded Content มองหา LongdoMapSDK และเลือก Embedded เป็น Embedded & Sign

    ![Screen Shot 2015-08-13 at 2.17.59 PM](https://usermap.longdo.com/ipao/github_host/how4_1.png)


5. ไปที่ __ViewController.swift__ 
    - import ```LongdoMapSDK```
    - เพิ่ม ```MKMapViewDelegate``` ให้กับ class
    - สร้างตัวแปร ```@IBOutlet weak var map: LongdoMapView!```
    
    ```swift
    import LongdoMapSDK

    class ViewController: UIViewController, MKMapViewDelegate {
        @IBOutlet weak var map: LongdoMapView!
    ```


6. ไปที่ __Main.storyboard__ ลาก UIView ไปที่ View Controller สำหรับแสดงผลแผนที่ กำหนด constraint ตามที่ต้องการให้เรียบร้อย

    ![](https://usermap.longdo.com/ipao/github_host/how3_5.png)


7. เลือกที่ View ที่จะใช้ในการแสดงแผนที่ แล้วไปที่ __indentity inspector__ (ปุ่มที่ 3 ของแถบด้านขวา) เลือก Class เป็น __LongdoMapView__

    ![Screen Shot 2015-08-13 at 2.33.28 PM](https://usermap.longdo.com/ipao/github_host/how3_6.png)


8. กำหนดค่าใน Storyboard
    - ไปที่ __Connection Inspector__ (ปุ่มสุดท้ายของแถบด้านขวา) แล้วลากเม้าส์จากวงกลมของ __New Referencing Outlet__ ไปที่ __View Controller__ ทางด้านซ้าย แล้วปล่อยเม้าส์ จากนั้นเลือก __map__
    - จาก __Connection Inspector__ ลากเม้าส์จากวงกลมของ __delegate__ ไปที่ __View Controller__ ทางด้านซ้าย แล้วปล่อยเม้าส์

    ![Screen Shot 2015-08-13 at 2.34.39 PM](https://usermap.longdo.com/ipao/github_host/how3_7.png)


9. กลับไปที่ __ViewController.swift__ แล้วเพิ่มคำสั่งต่อไปนี้ลงในส่วนของ ```viewDidLoad()```

    ```swift
    //กรณีใช้ Online API
    map.setKey("LONGDO_MAP_DEMO_API_KEY")
    //กรณีใช้ Longdo Box (หากมี referer restrictions ให้เพิ่ม longdo://[bundleid] ในฝั่ง server เพิ่มเติม)
    map.boxDomain = URL(string: "https://yourdomain.com")

    map.addLMOverlay(LMMode.POI)
    ```
    โดยที่ LONGDO_MAP_DEMO_API_KEY คือ API Key ที่ได้รับมาจาก [เว็บไซต์ Longdo Map](https://github.com/MetamediaTechnology/longdo-map-demo-ios/wiki/%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%82%E0%B8%AD-API-Key-%E0%B8%AA%E0%B8%B3%E0%B8%AB%E0%B8%A3%E0%B8%B1%E0%B8%9A%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%83%E0%B8%8A%E0%B9%89%E0%B8%87%E0%B8%B2%E0%B8%99-Longdo-Map)
 
    ![Screen Shot 2015-08-13 at 2.36.36 PM](https://usermap.longdo.com/ipao/github_host/apikey.png)


10. เพิ่ม function ด้านล่างลงใน class ViewController

    ```swift
    func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
        let annView = map.mapView(mapView, viewFor: annotation)
        //Developer additional code
        return annView
    }

    func mapView(_ mapView: MKMapView, rendererFor overlay: MKOverlay) -> MKOverlayRenderer {
        let overlayRenderer = map.mapView(mapView, rendererFor: overlay)
        //Developer additional code
        return overlayRenderer
    }

    func mapView(_ mapView: MKMapView, regionDidChangeAnimated animated: Bool) {
        map.mapView(mapView, regionDidChangeAnimated: animated)
        //Developer additional code
    }
    ```


11. รัน Application (⌘+R) จะได้แผนที่ ใช้งานได้ดังภาพ

    ![Screen Shot 2015-08-13 at 2.36.55 PM](https://usermap.longdo.com/ipao/github_host/ss.png)

    [ดูตัวอย่างโปรแกรมที่เสร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios)