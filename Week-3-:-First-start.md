# Mobile Application
เริ่มออกแบบแอปเบื้องต้นโดยเริ่มจากหน้าต่างแอป ปุ่มต่างๆ เเละมี sliding up
## code (xml)
![](https://cdn.discordapp.com/attachments/483617698157428737/691651621372952706/unknown.png)
![](https://cdn.discordapp.com/attachments/483617698157428737/691654594744418484/unknown.png)
![](https://cdn.discordapp.com/attachments/483617698157428737/691654686553669732/unknown.png)
![](https://cdn.discordapp.com/attachments/483617698157428737/691654777167413318/unknown.png)

## Application main
![](https://cdn.discordapp.com/attachments/483617698157428737/691653531043758170/unknown.png)
## Sliding up and code (java)
![](https://media.discordapp.net/attachments/483617698157428737/691653914772373534/unknown.png?width=258&height=522)
![](https://media.discordapp.net/attachments/483617698157428737/691656107193532506/unknown.png)

## รูปแบบDatabaseที่เก็บข้อมูลตำแหน่งป้ายรถบนFirebase Firestore
![](https://media.discordapp.net/attachments/483617698157428737/692009126816907264/unknown.png?width=1362&height=677)

***
# Hardware
## **Circuit Diagram**
![Circuit Diagram](https://cdn.discordapp.com/attachments/483617698157428737/691577525553463327/circuitdia.png)
**ปัญหาที่พบ :**
ซิมที่จะนำมาใช้กับModule GSM ที่เป็น2Gหาได้ยาก และModule 3G มีราคาสูง
 
**การแก้ปัญหา :**
ปรับเปลี่ยนมาใช้WiFiในการส่งข้อมูลแทนซึ่งมีBuildinอยู่ในตัวNodeMCUESP8266
