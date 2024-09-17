1. สร้าง Project ใหม่บนโปรแกรม XCode จากเมนูหรือหน้าแรก

    ![New Project](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/1.1.png)


2. เลือก iOS ที่แท็บด้านบนแล้วเลือก App กดปุ่ม Next

    ![Select Type](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/2.1.png)

3. ตั้งชื่อ Product Name และเลือก Interface เป็น SwiftUI กดปุ่ม Next

    ![Setup Project](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/3.1.png)

4. บันทึกโปรเจกต์บนเครื่องคอมพิวเตอร์ในตำแหน่งที่ต้องการ

5. ทำการ Add Packages
    - ไปที่เมนู Files และเลือก Add Packages...

    ![Menu Add Packages](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/5.1.png)

    - วางลิงก์ https://github.com/MetamediaTechnology/longdo-map-ios-framework ลงที่ด้านบนขวาของหน้าต่างที่แสดงขึ้นมา
    - Dependency Rules เลือก Up to Next Major Version
    - คลิกปุ่ม Add Package

    ![Add Packages](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/5.2.png)

    - คลิกปุ่ม Add Package ที่ Popup อีกครั้ง

    ![Confirm Add Packages](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/5.3.png)

6. กรณีมีหลาย Target ให้ทำการเลือก Framework เพิ่มเติมในแต่ละ Target (หากมี Framework ปรากฏอยู่แล้วสามารถข้ามขั้นตอนนี้ไป)
    - เลือกชื่อ Project ที่แท็บด้านซ้าย

    ![Select Project](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/6.1.png)

    - ที่ด้านซ้ายของตรงกลาง เลือก TARGETS ที่จะเพิ่ม framework
    - ที่แท็บด้านบนเลือก General

    ![Select Window](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/6.2.png)

    - คลิกปุ่มบวกด้านล่างในส่วนของ Frameworks, Libraries, and Embedded Content
    - เลือก LongdoMapFramework จากหน้าต่างที่แสดงขึ้นมา แล้วคลิกปุ่ม Add

    ![Add Framework](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/6.3.png)

7. เลือก __ContentView__ ที่แท็บด้านซ้าย หรือไฟล์ view ที่ต้องการเพิ่มแผนที่

    ![Edit Code](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/7.1.png)

    - แก้ไขโค้ดให้มีลักษณะตามด้านล่าง และกำหนด [apikey](https://map.longdo.com/docs/javascript/getapi) ในบรรทัด ```map.apiKey = ""``` ให้เป็นไปตามรหัสที่ลงทะเบียนไว้
    
    ```swift
    import SwiftUI
    import LongdoMapFramework

    struct ContentView: View {
        let map = LongdoMap()
        var body: some View {
            VStack {
                Map(map: map)
                    .ignoresSafeArea()
            }
        }
    }

    #Preview {
        ContentView()
    }

    struct Map: UIViewRepresentable {
        var map: LongdoMap
    
        func makeUIView(context: Context) -> LongdoMap {
            map.apiKey = ""
            map.render()
            return map
        }
    
        func updateUIView(_ uiView: LongdoMap, context: Context) {
        
        }
    }
    ```

8. ทดสอบการใช้งานโดยเลือก device ที่ต้องการ ในที่นี้จะเลือก iPhone 16 ซึ่งเป็น simulator และกดปุ่ม run รูปสามเหลี่ยม

    ![Run App](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/8.1.png)

    - ตัวอย่าง application เมื่อ run สำเร็จ

    ![Finish APp](https://usermap.longdo.com/ipao/github_host/sdk_tutorial/finish.png)

    [ดูตัวอย่างโปรแกรมที่เสร็จแล้ว](https://github.com/MetamediaTechnology/longdo-map-demo-ios)