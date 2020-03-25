# Mobile Application
หลังจากที่เราสามารถวาด Direction ได้เเล้วจากนั้นจะทำการ get ค่า distance และ time
**การดึงค่า distance**
![](https://media.discordapp.net/attachments/483617698157428737/692216480959430697/unknown.png?width=636&height=523)

ในส่วนของเวลานี้จะทำการสมมติว่า รถที่ความเร็ว 30 km/h เพราะ... 
1. direction ที่กำหนดนั้นเป็นการวาดด้วย walking mode เหตุผลที่ต้องใช้โหมดนี้เพราะมีบางจุดที่รถนั้นไม่สามารถที่จะ Uturn ได้หากเราใช้ driver mode
1. การใช้ walking mode จะยังสามารถได้ distance เท่ากับ driving mode แต่ที่ต่างกันคือเวลาเพราะ ความเร็วของรถกับความของการเดินยังไงก็ต้องเกิดความแตกต่าง

**Walking mode**

![](https://media.discordapp.net/attachments/483617698157428737/692226125186727966/unknown.png)

**Driving mode**

![](https://cdn.discordapp.com/attachments/483617698157428737/692226246624673822/unknown.png)

จากนั้นเราจะทำให้ map เกิดการอัปเดตตลอดเวลาโดยการใช้ Libraly คือ timer เพื่อวนลูปแบบไม่ให้ลูปมันเร็วจนเกินไป

![](https://cdn.discordapp.com/attachments/483617698157428737/692229581578436608/unknown.png)

***
# Hardware


***
# Simulating Script
Write file
มีโปรแกรมนี้เพื่อนำค่าจากข้อมูลที่ได้จากgpsที่ถูกเก็บในไฟล์ ส่งค่าไปยังfirebaseเพื่อแสดงข้อมูลที่ได้รับมา

![](https://scontent.fbkk12-2.fna.fbcdn.net/v/t1.15752-9/90785126_511412606190768_7684543142267191296_n.png?_nc_cat=105&_nc_sid=b96e70&_nc_eui2=AeEaYbJR6ibRsRg8S7pQ4pAu5rZY3RUSefBNZOf9wXpix5AeS7zM2vUHrZgOrRwE5dpUY78_V2BB0ohAiRah6g9ucIu376TGCjI2N5AWptTbjw&_nc_ohc=J8EG-YeW42AAX_Ah27P&_nc_ht=scontent.fbkk12-2.fna&oh=3a0b9c39edc55759ceb91cb9773d52b1&oe=5EA0A895)

1.ส่วนของตัวcodeขั้นแรกเราได้import osเข้ามา เพื่อทำการเรียกไฟล์หรือเขียนไฟล์

2.เราใช้library pyrebase เพื่อจะสามารถติดต่อกับตัวfirebase 

3.เชื่อมต่อกับfirebase ด้วยการนำข้อมูลconfigเข้ามา และทำการดึงค่าconfigเพื่อติดต่อกับฐานข้อมูล

4.ทำการเพิ่มชื่อไฟล์ที่จะทำการดึงค่า

5.ใช้ลูปforเพื่อให้โปรแกรมนั้นอ่านค่าทีล้ะบรรทัด

6.นำค่าที่ได้มาส่งไปยังfirebase

7.เราจะทำให้ค่าที่รับมารับช้าลงด้วยคำสั่ง time.sleep
