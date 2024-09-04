1. สร้าง Project ใหม่บนโปรแกรม XCode เลือก App

    ![New Project](https://usermap.longdo.com/ipao/github_host/sdk4.1.png)


2. ตั้งค่าโปรเจกต์ตามที่ต้องการ

    ![Setting](https://usermap.longdo.com/ipao/github_host/sdk4.2.png)

    - บันทึกโปรเจกต์บนเครื่องคอมพิวเตอร์ในตำแหน่งที่ต้องการ


3. ทำการ Add Packages
    - ไปที่เมนู Files และเลือก Add Packages...
    - วางลิงก์ https://github.com/MetamediaTechnology/longdo-map-ios-framework ลงที่ด้านบนขวาของหน้าต่างที่แสดงขึ้นมา
    - Dependency Rules เลือก Up to Next Major Version
    - คลิกปุ่ม Add Package

    ![Add Packages](https://usermap.longdo.com/ipao/github_host/sdk4.3.png)


4. กรณีมีหลาย Target ให้ทำการเลือก Framework เพิ่มเติมในแต่ละ Target (หากมี Framework ปรากฏอยู่แล้วสามารถข้ามขั้นตอนนี้ไป)
    - ไปที่แท็บ General ใน Project Settings
    - คลิกปุ่มบวกด้านล่างในส่วนของ Frameworks, Libraries, and Embedded Content
    - เลือก LongdoMapFramework จากหน้าต่างที่แสดงขึ้นมา แล้วคลิกปุ่ม Add

    ![Frameworks, Libraries, and Embedded Content](https://usermap.longdo.com/ipao/github_host/sdk4.4.1.png)
    ![LongdoMapFramework](https://usermap.longdo.com/ipao/github_host/sdk4.4.2.png)
   

5. ไปที่ __ViewController.swift__ หรือไฟล์ที่ต้องการเพิ่มแผนที่
    - เพิ่ม import ```LongdoMapFramework```
    - สร้างตัวแปร ```@IBOutlet weak var map: LongdoMap!```
    
    ```swift
    import LongdoMapFramework

    class ViewController: UIViewController {
        @IBOutlet weak var map: LongdoMap!
    ```


6. ไปที่ __Main.storyboard__ ลาก WebKit View ไปที่ View Controller สำหรับแสดงผลแผนที่ กำหนด constraint ตามที่ต้องการให้เรียบร้อย

    ![WebKit View](https://usermap.longdo.com/ipao/github_host/sdk4.6.png)


7. เลือกที่ View ที่จะใช้ในการแสดงแผนที่ แล้วไปที่ __Indentity Inspector__ (ปุ่มที่ hi-light สีชมพูด้านบนขวาตามรูป) เลือก Class เป็น __LongdoMap__

    ![Indentity Inspector](https://usermap.longdo.com/ipao/github_host/sdk4.7.png)


8. กำหนดค่าใน Storyboard
    - ไปที่ __Connection Inspector__ (ปุ่มสุดท้ายของแถบด้านขวา) แล้วลากเม้าส์จากวงกลมของ __New Referencing Outlet__ ไปที่ __View Controller__ ทางด้านซ้าย แล้วปล่อยเม้าส์ จากนั้นเลือก __map__

    ![Connection Inspector](https://usermap.longdo.com/ipao/github_host/sdk4.8.png)


9. กำหนด [apiKey](https://map.longdo.com/docs/javascript/getapi) ใน viewDidLoad

    ```swift
    map.apiKey = "YOUR_API_KEY"
    ```


10. สั่ง `map.render()` ใน viewDidLoad

    ```swift
    map.render()
    ```


11. ลองใช้งานฟังก์ชั่น function อื่นๆ ใน class ViewController และกำหนด `map.options.onReady` ใน viewDidload ก่อนบรรทัด `map.render()` เรียกมายัง function ที่สร้าง เพื่อให้เรียกใช้ทันทีหลังโปรแกรมสร้างแผนที่เสร็จ

    ```swift
    func test() {
        if let loc = map.call(method: "location", args: nil) {
            let home = map.createSphereObject("Marker", with: [loc, ["detail": "Home"]])
            let _ = map.call(method: "Overlays.add", args: [home])
            let _ = map.objectCall(sphereObject: home, method: "pop", args: [true])
        }
    }
    ```

    ```swift
    map.options.onReady = test
    ```


12. รัน Application (⌘+R) จะได้แผนที่ ใช้งานได้ดังภาพ

    ![ภาพการรันแอปพลิเคชั่น](https://usermap.longdo.com/ipao/github_host/ss4.png)

    [ดูตัวอย่างโปรแกรมที่เสร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios)