# Mobile Application
มาสารถที่จะนำค่า Direction จากตำแหน่งสองตำแหน่งมาใช้งานได้
โดยขั้นตอนแรกจะเป็นการค่า Lat Long มาทำให้เป็น URL สำหรับ Google map

![](https://cdn.discordapp.com/attachments/483617698157428737/692215911284867134/unknown.png)

จากนั้นจะเข้าสู่กระบวนการแปลงลิงค์ Google ให้เป็น JSON ตาม method ต่างๆ

![](https://media.discordapp.net/attachments/483617698157428737/692215986887327784/unknown.png?width=507&height=523)

![](https://cdn.discordapp.com/attachments/483617698157428737/692216054876733541/unknown.png)

![](https://cdn.discordapp.com/attachments/483617698157428737/692216480959430697/unknown.png)

![](https://cdn.discordapp.com/attachments/483617698157428737/692216537599180911/unknown.png)

ผลลัพธ์ที่ได้

![](https://cdn.discordapp.com/attachments/483617698157428737/692217703850573840/unknown.png)

***
# Hardware


***
# Simulating Script
เนื่องจากในบ้างครั้งสัญญาณgpsอาจไม่ได้มีทุกที่ เราจึงใช้วิธีแก้โดยการเขียนโปรแกรมอ่านค่าจากgps เพื่อให้ตัวโปรแกรมรับค่ามาแล้วทำการจัดเก็บลงในไฟล์ โดยใช้โปรแกรมpython เพื่อป้องกันในกรณีที่gpsไม่มีสัญญาณ ซึ่งจะทำให้ใช้appได้ในทุกสถานที่ 

![](https://scontent.fbkk9-2.fna.fbcdn.net/v/t1.15752-9/90246715_163671688047295_8206096457132933120_n.png?_nc_cat=109&_nc_sid=b96e70&_nc_eui2=AeEANGO0Hs0qZGwyO4Pry1vTSOo4oHEkzyw5c98eXEbeOhU-VSxNXzN_NbwK7WBni-ZQru_AfXWZSXxD3gCwEhc6WMjFceI9JsCm4kHHYasU_w&_nc_ohc=NQoTGb0lLeAAX-isHZR&_nc_ht=scontent.fbkk9-2.fna&oh=fa83776cb812df3e14d1429e30f569e2&oe=5E9EFD0A)

1.ส่วนของตัวcodeขั้นแรกเราได้import osเข้ามา เพื่อทำการเรียกไฟล์หรือเขียนไฟล์

2.เราใช้library pyrebase เพื่อจะสามารถติดต่อกับตัวfirebase 

3.เชื่อมต่อกับfirebase ด้วยการนำข้อมูลconfigเข้ามา และทำการดึงค่าconfigเพื่อติดต่อกับฐานข้อมูล

4.ใช้ลูปwhileเพื่อสามารถรับค่าที่ส่งมาได้เรื่อยๆ

5.เพิ่มชื่อไฟล์ที่จะเก็บค่าลงไปและกำหนดข้อมูลของbusไว้ โดยจะมีค่าของ date,ค่าของlatlng  และค่าของtime

6เราจะส่งค่าที่รับมาลงในไฟล์ที่กำหนดไว้

7.เราจะทำให้ค่าที่รับมารับช้าลงด้วยคำสั่ง time.sleep
