# Mobile Application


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
