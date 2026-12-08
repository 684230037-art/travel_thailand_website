# Travel Thailand Website

เว็บไซต์ท่องเที่ยวประเทศไทย 5 หน้า พร้อมหน้ารายละเอียดสถานที่และตัวกรองหมวดหมู่ (HTML / CSS / JavaScript)

## ไฟล์หลัก

| ไฟล์ | รายละเอียด |
| --- | --- |
| `index.html` | หน้าแรก |
| `destinations.html` | จุดหมายปลายทาง พร้อมตัวกรอง |
| `place.html` | รายละเอียดสถานที่ (เปิดจากการ์ด) |
| `trips.html` | แนะนำทริป |
| `tips.html` | เคล็ดลับการเดินทาง |
| `contact.html` | ติดต่อเรา |
| `style.css` | รูปแบบเว็บไซต์ responsive |
| `script.js` | ตัวกรองและการแสดงรายละเอียด |
| `images/` | ภาพ SVG fallback กรณีรูปออนไลน์โหลดไม่ได้ |

## เปิดใช้งาน

เปิด `index.html` ในเบราว์เซอร์ได้ทันที หรือรันเซิร์ฟเวอร์ท้องถิ่น:

```bash
python -m http.server 8000
```

แล้วเปิด http://localhost:8000

## หมายเหตุ

- รูปถ่ายใช้ URL จาก Unsplash ต้องเชื่อมต่ออินเทอร์เน็ต หากโหลดไม่ได้จะเปลี่ยนเป็นภาพ SVG สำรองใน `images/` โดยอัตโนมัติ
- รูปพระนครศรีอยุธยา (`images/ayutthaya-wat-mahathat.jpg`) ใช้ภาพจาก Wikimedia Commons
- ก่อนส่งงานแนะนำให้แก้ข้อมูลผู้จัดทำใน `contact.html` ให้เป็นข้อมูลจริง

## เครดิตภาพ

- ภาพวัดมหาธาตุ จังหวัดพระนครศรีอยุธยา — Diego Delso, CC BY-SA 3.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Templo_Mahathat,_Ayutthaya,_Tailandia,_2013-08-23,_DD_16.jpg)
- ภาพอื่น ๆ — [Unsplash](https://unsplash.com)

