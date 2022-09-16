1. สร้าง Project ใหม่บนโปรแกรม XCode เลือก Single View Application

    ![](https://usermap.longdo.com/ipao/github_host/how1.png)


2. ตั้งค่าโปรเจกต์ตามที่ต้องการ

    ![](https://usermap.longdo.com/ipao/github_host/how3_2.png)

    - บันทึกโปรเจกต์บนเครื่องคอมพิวเตอร์ในตำแหน่งที่ต้องการ


3. ทำการ Add Packages
    - ไปที่เมนู Files และเลือก Add Packages...
    - วางลิงก์ https://github.com/MetamediaTechnology/longdo-map-sdk-ios ลงที่ด้านบนขวาของหน้าต่างที่แสดงขึ้นมา
    - Dependency Rules เลือก Up to Next Major Version
    - คลิกปุ่ม Add Package

    ![Add Packages](https://usermap.longdo.com/ipao/github_host/sdk3.3.png)


4. กรณีมีหลาย Target ให้ทำการเลือก Framework เพิ่มเติมในแต่ละ Target (หากมี Framework ปรากฏอยู่แล้วสามารถข้ามขั้นตอนนี้ไป)
    - ไปที่แท็บ General ใน Project Settings
    - คลิกปุ่มบวกด้านล่างในส่วนของ Frameworks, Libraries, and Embedded Content
    - เลือก LongdoMapSDK จากหน้าต่างที่แสดงขึ้นมา แล้วคลิกปุ่ม Add

    ![Frameworks, Libraries, and Embedded Content](https://usermap.longdo.com/ipao/github_host/sdk3.4.1.png)
    ![LongdoMapSDK](https://usermap.longdo.com/ipao/github_host/sdk3.4.2.png)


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

    map.add(LMLayer(mode: .POI))
    ```
    โดยที่ LONGDO_MAP_DEMO_API_KEY คือ API Key ที่ได้รับมาจาก [เว็บไซต์ Longdo Map](https://map.longdo.com/docs/javascript/getapi)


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