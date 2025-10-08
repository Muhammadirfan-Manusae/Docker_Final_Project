# my_docker_project

โปรเจกต์ตัวอย่าง: Flask web application ที่รันบน Docker พร้อมฐานข้อมูล 3 ชนิด (PostgreSQL, InfluxDB, Cassandra) โดยใช้ Docker Compose ในการจัดการหลายคอนเทนเนอร์พร้อมกัน  
โปรเจกต์นี้เหมาะสำหรับการเรียนรู้ DevOps เบื้องต้น การทดสอบการเชื่อมต่อบริการ และการตั้งค่าพื้นฐานสำหรับระบบที่ต้องการเก็บข้อมูลหลายรูปแบบ

---

## โครงสร้างโปรเจกต์
```
my_docker_project/
├─ app/
│  └─ app.py                # โค้ด Flask app (entrypoint)
├─ Dockerfile               # สร้าง image ของแอป (non-root user, install requirements)
├─ docker-compose.yml       # รัน services: web + postgres + influxdb + cassandra
├─ requirements.txt         # รายการ dependencies
├─ .env                     # ค่า environment ตัวอย่าง (ไม่ควร commit ข้อมูลจริง)
├─ .dockerignore            # ป้องกันไฟล์ไม่จำเป็นถูกคัดลอกเข้า image
└─ README.md                # เอกสารนี้
```

---

## ภาพรวมสถาปัตยกรรม (Architecture Diagram)
แบบกล่องระบบ (สไตล์ที่คุณเลือก — มีไอคอน/กล่องแยกแต่เป็นข้อความ)
```
+---------------------+
|      Docker Host    |
|  (machine / laptop) |
|                     |
|  +---------------+  |
|  |   flask_app   |<-----> HTTP (5000)
|  |  (Container)  |             
|  +---------------+
|     |    |     |
|     |    |     |
|     v    v     v
| +------+ +------+ +--------+
| |Post- | |Influx| |Cassa-  |
| |gres  | | DB   | |ndra    |
| |(5432)| |(8086)| |(9042)  |
| +------+ +------+ +--------+
+---------------------+
```

คำอธิบาย: Web App (Flask) เป็น service หลัก ซึ่งเชื่อมต่อกับฐานข้อมูลทั้ง 3 ตามจุดประสงค์:
- PostgreSQL: เก็บข้อมูลเชิงโครงสร้าง (relational data)
- InfluxDB: เก็บ time-series data (metrics, sensor, logs)
- Cassandra: เก็บข้อมูลที่ต้องการ scalability และการกระจายข้อมูล

---

## ข้อดีของแต่ละฐานข้อมูล (สรุปเหมือนของเพื่อน)
- **PostgreSQL**: ฐานข้อมูล relational ที่มีความน่าเชื่อถือสูง, รองรับ SQL queries, ACID transactions, เหมาะกับข้อมูลที่มีความสัมพันธ์กัน
- **InfluxDB**: ออกแบบมาสำหรับ time-series data เช่น metrics, log, sensor data — อ่านเขียนเร็ว และมี retention policy ที่จัดการข้อมูลย้อนหลังได้ดี
- **Cassandra**: NoSQL แบบ distributed ที่รองรับการ scale แนวนอนสูง, ไม่มี single point of failure, เหมาะกับระบบที่ต้องการ availability สูงและปริมาณข้อมูลมหาศาล

---

## วิธีใช้งาน (ตัวอย่าง) — ภาษาไทย

1. เตรียมไฟล์ `.env` (ตัวอย่างมีให้ใน repo) — อย่าใส่รหัสจริงใน repo สาธารณะ
2. สร้างและรันทั้งหมดด้วย Docker Compose:
```bash
docker compose up --build
```
หรือถ้ายังใช้ docker-compose แบบเก่า:
```bash
docker-compose up --build
```

3. เปิดเบราว์เซอร์ไปที่:
```
http://localhost:5000
```
(หน้าเว็บจะตอบกลับจาก Flask app ถ้าทุก service พร้อม)

4. คำสั่งตรวจสอบสถานะ:
```bash
docker ps
docker compose logs -f
docker compose ps
```

5. หยุดและล้าง resource (รวม volumes ถ้าต้องการล้างข้อมูล):
```bash
docker compose down
docker compose down -v
```

---

## Healthcheck และ Restart policy — ทำไมสำคัญ
- **Healthcheck**: ช่วยให้ระบบตรวจสอบว่า service พร้อมใช้งานหรือไม่ก่อนให้บริการอื่น ๆ ขึ้นต่อ เช่น web จะรอให้ฐานข้อมูลพร้อมก่อนใช้งานจริง
- **Restart policy**: กำหนดให้ container รีสตาร์ทเมื่อเกิดปัญหา (`unless-stopped`) ช่วยเพิ่มความทนทานของระบบ

---


## Troubleshooting เบื้องต้น
- ถ้า web ไม่ขึ้น ให้ตรวจ logs:
```bash
docker compose logs web
docker compose logs postgres
```
- ถ้า database ใช้ไม่ได้ ให้ตรวจ env (username/password) และ volumes ว่าถูก mount ถูกต้องหรือไม่

---

