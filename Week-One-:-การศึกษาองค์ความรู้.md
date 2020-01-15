# Mobile application
การเขียน mobile app สามารถเขียนได้ 2 ทาง
1. Native app เป็นการเขียนแอปบน platfrom เฉพาะทาง เช่น Android จะใช้ภาษา Java,Kotlin จะเขียนบนโปรแกรม Android studio หรือ Eclipse. IOS จะใช้ภาษา Object C, Swift จะเขียนบนโปรแกรม Xcode. ข้อดีของ Native app คือมีพวกฟังก์ชั่นต่างๆให้เลือกใช้มากมายทำให้สามารถเขียนแอปได้อย่างมีประสิทธิภาพ. ข้อเสียคือแอปสามารถใช้ได้แค่กับ platform นั้นๆที่สนับสนุน อีกทั้งยังมีเรื่องของภาษาที่ค่อนข้างยาก เเละต้องใช้กลุ่มคนที่มีวคามสามารถ
1. Hybrid/Corss app เป็นการเขียนแอปบนเว็บเเละยังเขียนแอปบน platform บางอันได้ด้วย ภาษาตัวอย่างเช่น HTML CSS JavaScript 
เป็นต้น ส่วน platform ยกตัวอย่างเช่น PhoneGap Ionic Framework7 เป็นต้น ข้อดีคือมีภาษาที่เข้าใจง่าย แอปที่เขียนมาสามารถใช้ได้ทั้ง IOS เเละ Android ส่วนข้อเสียก็คือประสิทธิภาพในการทำงานที่อาจจะช้ากว่า Native App

***

# Hardware

 **GPS Module**

 GPS Module GY-GPS6MV2

![](https://cdn3.volusion.com/btfzd.umflq/v/vspfiles/photos/231-2.jpg?v-cache=1469539563)

ส่งค่าออกมาเป็น พิกัด Latitude,  Longitude, อัตราเร็ว, ความสูง

 **Sim card Module**

 SIM800L GPRS GSM module (2G)

![](https://cu.lnwfile.com/8y39qb.jpg)

เชื่อมต่อinternet, โทร, ส่งSMSได้

 **GSM, GPRS & GPS Module**

 A9G

![](https://www.elecrow.com/pub/media/catalog/product/cache/74c1057f7991b4edb2bc7bdaa94de933/a/9/a9g_development_board_1.jpg)

เป็น GSM, GPRS, GPS ในตัวเดียวกัน

 **Battery**

 Panasonic NCR18650BD power 10A 3000mAh 18650 lithium battery (3.7V)

 ![](https://cf.shopee.co.th/file/bba0c68d9720c28fe2ebef47c42c41b2)

 **Battery Charging and Protect**

 1a lithium battery charging and protect one plate + protection 2-in-1 18650 lithium battery charging board

![](https://j.lnwfile.com/mto91v.jpg)

moduleสำหรับcharge battery li-ion แบบ 18650 และป้องกันbatteryเสียหาย

**Single Board Computer & Microcontroller**

  1.Arduino Uno R3 R เป็นบอร์ด Arduino ที่ได้รับความนิยมมากที่สุด เนื่องจากราคาไม่แพง ส่วนใหญ่โปรเจคและ Library ต่างๆ ที่พัฒนาขึ้นมา Support จะอ้างอิงกับบอร์ดนี้เป็นหลัก และข้อดีอีกอย่างคือ กรณีที่ MCU เสีย ผู้ใช้งานสามารถซื้อมาเปลี่ยนเองได้ง่าย

  2. Raspberry Pi Zero
เป็นรุ่นที่มีราคาถูกที่สุด แต่มันคงใช้ CPU BCM2835 มารันที่สัญญาณนาฬิกาเพิ่มขึ้นเป็น 1 GB. ใช้ RAM 512 MB. พร้อมลดชิปอื่นๆออกจากบอร์ด เหลือเพียง CPU. และภาคจ่ายไฟ ส่วน Port. ต่างๆก็เหลือ USB 1 Port , GPIO 40 Pin , RCA Composit และ HDMI
              ซึ่งตัวมันมีขนาดเล็ก จึงทำให้สามารถนำไปใช้ในการพัฒนาหุ่นยนต์ โดรน อุปกรณ์อิเล็กทรอนิกส์อื่นๆได้ง่าย หรือจะใช้ฝึกเขียนโปรแกรมก็ได้

  3. ESP8266 ESP-01
ESP8266 ESP-01 เป็นรุ่นที่มีขาต่อออกมาข้างนอก จึงสามารถต่อกับบอร์ดทดลองได้ง่าย มีขา GPIO 4 ขา คือ GPIO0 , GPIO1, GPIO2 , GPIO3
ติดต่อกับ WI-FI แบบ Serial สามารถเขียนโปรแกรมลงไปในชิฟ โดยใช้ Arduino IDE ได้

