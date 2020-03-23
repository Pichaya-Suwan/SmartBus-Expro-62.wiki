# Mobile Application
เริ่มออกแบบแอปเบื้องต้นโดยเริ่มจากหน้าต่างแอป ปุ่มต่างๆ เเละมี sliding up
![](https://cdn.discordapp.com/attachments/483617698157428737/691651621372952706/unknown.png)


***
# Hardware
**Circuit Diagram**
![Circuit Diagram](https://cdn.discordapp.com/attachments/483617698157428737/691577525553463327/circuitdia.png)
**ปัญหาที่พบ :**
ซิมที่จะนำมาใช้กับModule GSM ที่เป็น2Gหาได้ยาก และModule 3G มีราคาสูง
 
**การแก้ปัญหา :**
ปรับเปลี่ยนมาใช้WiFiในการส่งข้อมูลแทนซึ่งมีBuildinอยู่ในตัวNodeMCUESP8266
