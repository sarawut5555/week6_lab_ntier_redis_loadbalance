# งาน WEEK 10
### N-Tier Architecture, Caching Strategy และ Load Balancing
## 👤 **ข้อมูลนักศึกษา**
* **ชื่อ** : ศราวุฒิ ข่ายแก้ว
* **สาขา** : วิศวกรรมคอมพิวเตอร์
* **รหัส** : 675430206076-1

## 🎯 วัตถุประสงค์การเรียนรู้
1.1 N-Tier Architecture: จาก Layer สู่ Tier

* 1.1.1 นักศึกษาสามารถอธิบายความแตกต่างระหว่าง Layer (Logical Separation) กับ Tier (Physical Separation) ได้อย่างชัดเจน
* 1.1.2 นักศึกษาสามารถระบุ Tier ที่จำเป็นสำหรับระบบขนาดกลาง และอธิบายเหตุผลในการแยก Tier ได้
* 1.1.3 นักศึกษาสามารถอธิบายว่า Docker Container ถูกใช้เป็นเครื่องมือในการทำ Physical Separation (Tier) อย่างไร

1.2 Caching Strategy

* 1.2.1 นักศึกษาสามารถอธิบายปัญหาด้าน Performance ที่เกิดขึ้นเมื่อไม่มี Cache และวิเคราะห์สถานการณ์ที่ Cache มีประโยชน์ได้
* 1.2.2 นักศึกษาสามารถอธิบาย Caching Patterns (Cache-Aside, Write-Through, Write-Behind) และเลือกใช้ให้เหมาะสมกับสถานการณ์ได้
* 1.2.3 นักศึกษาสามารถอธิบายปัญหาที่เกิดจาก Cache (Stale Data, Cache Invalidation, Thundering Herd) ได้

1.3 Load Balancing

* 1.3.1 นักศึกษาสามารถอธิบายหลักการ Load Balancing และเหตุผลที่ต้องใช้ได้
* 1.3.2 นักศึกษาสามารถเปรียบเทียบ Load Balancing Algorithms (Round-Robin, Least Connections, IP Hash) และเลือกใช้ให้เหมาะสมได้
* 1.3.3 นักศึกษาสามารถอธิบายความแตกต่างระหว่าง Vertical Scaling (Scale Up) กับ Horizontal Scaling (Scale Out) ได้
1.4 Quality Attributes & Trade-offs
* 1.4.1 นักศึกษาสามารถวิเคราะห์ผลกระทบของ Caching และ Load Balancing ต่อ Quality Attributes (Performance, Scalability, Availability) ได้
* 1.4.2 นักศึกษาสามารถระบุ Trade-offs ที่เกิดจากการเพิ่ม Cache Layer และ Load Balancer เข้าสู่ระบบได้

## 📐 N-Tier Design Guidelines
เมื่อไหร่ควรเพิ่ม Tier?

| สถานการณ์	Tier| ที่ควรเพิ่ม|	เหตุผล|
|:--|:--|:--|
| DB ถูก Query ซ้ำๆ ข้อมูลเดิม|	Cache Tier (Redis)|	ลดภาระ DB, เพิ่ม Response Speed|
| App Server รับ Load ไม่ไหว|	Load Balancer Tier + Scale App|	กระจายโหลด, เพิ่ม Throughput|
| ต้องการ SSL/Static Files|	Web Server Tier (Nginx)|	แยกงาน, ลดภาระ App|
| ต้อง Route ไปหลาย Services|	API Gateway Tier|	Single Entry Point, Auth centralized|
| ต้องการ Async Processing|	Message Queue Tier|	แยก Sync/Async, Loose Coupling|

**เมื่อไหร่ ไม่ควร เพิ่ม Tier?**
* ระบบเล็กมาก (ผู้ใช้ < 100 คน) → Over-engineering
* ทีมเล็ก (1-2 คน) → Complexity สูงเกินกว่าจะ Maintain ได้
* ยังไม่มีปัญหาด้าน Performance → Premature Optimization
* Budget จำกัดมาก → แต่ละ Tier = ต้นทุนเพิ่ม
        
    📌 หลักการสำคัญ: "เพิ่ม Tier เมื่อมีปัญหาจริง ไม่ใช่เพราะ 'น่าจะดี'"

---

## 📊 Caching Patterns — วิธีใช้ Cache อย่างถูกต้อง

### Pattern 1: Cache-Aside (Lazy Loading) ⭐
หลักการ: Application เป็นคนจัดการ Cache เอง — ตรวจ Cache ก่อน ถ้าไม่มีค่อย Query DB แล้วเก็บผลลัพธ์ใน Cache

* ข้อดี:
    * Application ควบคุม Cache ได้เต็มที่
    * Cache เฉพาะข้อมูลที่ถูกเรียกใช้จริง (ประหยัด Memory)
    * ง่ายต่อการ Implement

* ข้อเสีย:

    * Request แรกหลัง Cache หมดอายุ (Cold Start) จะช้า
    * ถ้า Cache กับ DB ไม่ Sync กัน → อาจได้ข้อมูลเก่า (Stale Data)

### Pattern 2: Write-Through (เปรียบเทียบ)
หลักการ: เขียนลง Cache และ DB พร้อมกัน ทุกครั้ง
* ข้อดี: Cache มีข้อมูลล่าสุดเสมอ ข้อเสีย: เขียนช้าลง (ต้องเขียน 2 ที่), Cache ข้อมูลที่อาจไม่มีใครอ่าน

### Pattern 3: Write-Behind (Write-Back) (เปรียบเทียบ)
หลักการ: เขียนลง Cache ก่อน แล้ว ค่อย เขียนลง DB ทีหลัง (Async)
* ข้อดี: เขียนเร็วมาก (ไม่ต้องรอ DB) ข้อเสีย: ถ้า Redis ล่มก่อนเขียนลง DB → ข้อมูลหาย! (ไม่เหมาะกับข้อมูลสำคัญ)

## ⚠️ ปัญหาที่ต้องระวังเมื่อใช้ Cache
1. Stale Data (ข้อมูลเก่า)

        Timeline:
          t=0s   User A อ่าน tasks → Cache MISS → ดึงจาก DB → เก็บใน Cache (TTL=60s)
          t=10s  User B แก้ไข task #5 → ลบ Cache (Invalidate)
          t=10s  User A อ่านอีกครั้ง → Cache MISS → ดึง DB ใหม่ ✅
        
          แต่ถ้าลืม Invalidate Cache ล่ะ?
          t=10s  User B แก้ไข task #5 → เขียน DB ✅ แต่ไม่ลบ Cache ❌
          t=11s  User C อ่าน tasks → Cache HIT → ได้ข้อมูลเก่า! 😱
        
          วิธีแก้: ① Invalidate Cache ทุกครั้งที่เขียน ② ตั้ง TTL สั้น

2. Cache Stampede / Thundering Herd (ฝูงควาย)

        สถานการณ์: Cache หมดอายุ + มี 1,000 requests พร้อมกัน

          t=60s  Cache หมดอายุ (TTL expired)
          t=60s  Request #1   → Cache MISS → Query DB
          t=60s  Request #2   → Cache MISS → Query DB   ← ทุก Request
          t=60s  Request #3   → Cache MISS → Query DB      ถาม DB พร้อมกัน!
          ...
          t=60s  Request #1000 → Cache MISS → Query DB  ← DB ล่ม! 💀

          วิธีแก้: 
          ① Lock — ให้เฉพาะ Request แรกไป Query DB ที่เหลือรอ
          ② Random TTL — TTL = 60 + random(0-10) วินาที ไม่หมดพร้อมกัน
          ③ Pre-warm — เติม Cache ก่อนหมดอายุ

3. Cache Invalidation (ลบ Cache ถูกจุด)

        "There are only two hard things in Computer Science: 
         cache invalidation and naming things." 
                                      — Phil Karlton
        
          ปัญหา: เมื่อสร้าง Task ใหม่ ต้องลบ Cache key ไหนบ้าง?
        
          ① tasks:all        ← ต้องลบ (รายการทั้งหมดเปลี่ยน)
          ② tasks:stats      ← ต้องลบ (สถิติเปลี่ยน)
          ③ tasks:5          ← ไม่ต้อง (Task #5 ไม่ได้ถูกแก้)
        
          วิธีจัดการ: ใช้ Key Pattern → ลบทุก key ที่ขึ้นต้นด้วย "tasks:*"