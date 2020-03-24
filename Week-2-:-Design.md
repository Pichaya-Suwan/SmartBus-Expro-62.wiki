# Mobile Application
### My frist app design
![](https://cdn.discordapp.com/attachments/483617698157428737/669188186097844234/1579617249271.jpg)
* ภาพด้านซ้ายเป็นหน้าแรกจะ show map ออกมาพร้อมบอกตำแหน่งป้าย bus stop(ตอนนี้ยังไม่มี idea map มากเท่าที่ควร)
* ภาพด้านขวาเป็นการโชว์ เวลาของรถที่จะมาถึงเเละเวลาที่จะถึงของสถานีถัดไป

### Link page
จะต้องสร้าง Object Intent ขึ้นมาเพื่อทำการ Link ไปยังเพจต่อไป หลังจากนั้นจะใช้คำสั่ง startActivity([name object]); 
https://www.figma.com/file/bANwU28D3LhKfRVulGB6ef/Smart-Bus?node-id=0%3A1

### My feature
ฟีเจอร์หลักที่ตอนนี้คาดว่าควรจะมี
* บอกเวลาที่กำลังจะถึงของรถ
* บอกเวลาที่ของแต่ป้ายที่จะถึงของรถ
* บอกตำแหน่งป้ายของรถที่จะจอด(อาจจะนำข้อมูลทางพิกัดทางภูมิศาสตร์)

***
# Hardware

ทดสอบส่งข้อมูล Integer ขึ้น NETPIE & Firebase โดยใช้ ESP8266

## **NETPIE**

![](https://media.discordapp.net/attachments/483617698157428737/669387588515397632/unknown.png)

* **ข้อดี**

   -รองรับ datasource หลากหลาย

* **ข้อเสีย**

   -มีdelayของข้อมูล

## **Firebase Realtime Database**

![](https://media.discordapp.net/attachments/483617698157428737/669389687013638168/unknown.png?width=1442&height=658)

* **ข้อดี**

   -ข้อมูลเป็นแบบRealtime

   -มีการจัดลำดับข้อมูลสะดวกต่อการจัดการและนำมาใช้

https://github.com/Pichaya-Suwan/SmartBus-Expro-62/blob/61d15415f6ef292c5491964bb42d273ea31e6f85/TestNETPIE%26Firebase.ino#L1-L138


