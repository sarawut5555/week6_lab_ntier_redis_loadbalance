# ENGCE301 — N-Tier Architecture, Caching Strategy & Load Balancing

## ข้อมูลนักศึกษา

| | ชื่อ | รหัสนักศึกษา |
|---|---|---|
| 1 | นายศราวุฒิ ข่ายแก้ว | 675430206076-1 |

- **สาขา:** วิศวกรรมคอมพิวเตอร์
- **วิชา:** ENGCE301 Software Engineering

---

## วัตถุประสงค์การเรียนรู้

### 1.1 N-Tier Architecture: จาก Layer สู่ Tier
- อธิบายความแตกต่างระหว่าง Layer (Logical Separation) กับ Tier (Physical Separation) ได้อย่างชัดเจน
- ระบุ Tier ที่จำเป็นสำหรับระบบขนาดกลาง และอธิบายเหตุผลในการแยก Tier ได้
- อธิบายว่า Docker Container ถูกใช้เป็นเครื่องมือในการทำ Physical Separation (Tier) อย่างไร

### 1.2 Caching Strategy
- อธิบายปัญหาด้าน Performance ที่เกิดขึ้นเมื่อไม่มี Cache และวิเคราะห์สถานการณ์ที่ Cache มีประโยชน์ได้
- อธิบาย Caching Patterns (Cache-Aside, Write-Through, Write-Behind) และเลือกใช้ให้เหมาะสมกับสถานการณ์ได้
- อธิบายปัญหาที่เกิดจาก Cache (Stale Data, Cache Invalidation, Thundering Herd) ได้

### 1.3 Load Balancing
- อธิบายหลักการ Load Balancing และเหตุผลที่ต้องใช้ได้
- เปรียบเทียบ Load Balancing Algorithms (Round-Robin, Least Connections, IP Hash) และเลือกใช้ให้เหมาะสมได้
- อธิบายความแตกต่างระหว่าง Vertical Scaling (Scale Up) กับ Horizontal Scaling (Scale Out) ได้

### 1.4 Quality Attributes & Trade-offs
- วิเคราะห์ผลกระทบของ Caching และ Load Balancing ต่อ Quality Attributes (Performance, Scalability, Availability) ได้
- ระบุ Trade-offs ที่เกิดจากการเพิ่ม Cache Layer และ Load Balancer เข้าสู่ระบบได้

---

## Software Architecture หลัก

| เป้าหมาย | สิ่งที่ควรเน้น |
|---|---|
| ตอบสนองเร็ว | Performance / Caching |
| ทนต่อการล่ม | High Availability / Redundancy |
| ปลอดภัย | Security Layer / Isolation |

### รูปแบบสถาปัตยกรรม

| รูปแบบ | ลักษณะ |
|---|---|
| Monolithic | รวมทุกอย่าง (Front + Back + DB) ไว้ในก้อนเดียว เริ่มต้นง่าย แต่ scale ยาก |
| Layered | จัดระเบียบเป็นชั้น ๆ แต่ยังอยู่บนเครื่องเดียวกัน |
| Client-Server | แยกการประมวลผล Front ↔ Back ออกจากกัน |
| N-Tier | แยก Layer ออกชัดเจน อยู่คนละ Process/Container |

### VM vs Docker Container

| | VM | Docker Container |
|---|---|---|
| OS | มี OS เต็ม ๆ อยู่ข้างใน | ไม่มี OS ของตัวเอง ใช้ kernel ของ Host |
| ขนาด | ใหญ่ (GB) | เล็กกว่ามาก (MB) |
| เริ่มต้น | ช้า (นาที) | เร็ว (วินาที) |
| วิธีใช้ | ต้องติดตั้ง OS เต็ม | pull image แล้วรัน container ได้เลย |

---

## N-Tier Architecture

Layer = Logical Separation — แบ่งโค้ดตามหน้าที่ แต่ยังอาจอยู่บน Process เดียวกัน  
Tier = Physical Separation — แยกออกเป็น Process, Container, หรือ Server คนละตัวกันจริง ๆ

### สถาปัตยกรรม 4-Tier ในโปรเจคนี้

```
[Browser / Client]
        ↓
  [Tier 1: Nginx]  ← Load Balancer + Static Files (port 80)
        ↓ Round-Robin
  [Tier 2: Node.js API × 3]  ← Business Logic
        ↓                ↓
  [Tier 3a: Redis]  [Tier 3b: PostgreSQL]
   Cache Layer        Persistent Database
```

### เมื่อไหร่ควรเพิ่ม Tier?

| สถานการณ์ | Tier ที่ควรเพิ่ม | เหตุผล |
|---|---|---|
| DB ถูก Query ซ้ำๆ ข้อมูลเดิม | Cache Tier (Redis) | ลดภาระ DB, เพิ่ม Response Speed |
| App Server รับ Load ไม่ไหว | Load Balancer Tier + Scale App | กระจายโหลด, เพิ่ม Throughput |
| ต้องการ SSL/Static Files | Web Server Tier (Nginx) | แยกงาน, ลดภาระ App |
| ต้อง Route ไปหลาย Services | API Gateway Tier | Single Entry Point, Auth centralized |
| ต้องการ Async Processing | Message Queue Tier | แยก Sync/Async, Loose Coupling |

### เมื่อไหร่ไม่ควรเพิ่ม Tier?

- ระบบเล็กมาก (ผู้ใช้ < 100 คน) → Over-engineering
- ทีมเล็ก (1-2 คน) → Complexity สูงเกินกว่าจะ Maintain ได้
- ยังไม่มีปัญหาด้าน Performance → Premature Optimization
- Budget จำกัดมาก → แต่ละ Tier = ต้นทุนเพิ่ม

> **หลักการสำคัญ:** "เพิ่ม Tier เมื่อมีปัญหาจริง ไม่ใช่เพราะ 'น่าจะดี'"

---

## Caching Strategy

### Pattern 1: Cache-Aside (Lazy Loading) ⭐

หลักการ: Application เป็นคนจัดการ Cache เอง — ตรวจ Cache ก่อน ถ้าไม่มีค่อย Query DB แล้วเก็บผลลัพธ์ใน Cache

ข้อดี:
- Application ควบคุม Cache ได้เต็มที่
- Cache เฉพาะข้อมูลที่ถูกเรียกใช้จริง (ประหยัด Memory)
- ง่ายต่อการ Implement

ข้อเสีย:
- Request แรกหลัง Cache หมดอายุ (Cold Start) จะช้า
- ถ้า Cache กับ DB ไม่ Sync กัน → อาจได้ข้อมูลเก่า (Stale Data)

### Pattern 2: Write-Through

หลักการ: เขียนลง Cache และ DB พร้อมกันทุกครั้ง

- ข้อดี: Cache มีข้อมูลล่าสุดเสมอ
- ข้อเสีย: เขียนช้าลง (ต้องเขียน 2 ที่), Cache ข้อมูลที่อาจไม่มีใครอ่าน

### Pattern 3: Write-Behind (Write-Back)

หลักการ: เขียนลง Cache ก่อน แล้วค่อยเขียนลง DB ทีหลัง (Async)

- ข้อดี: เขียนเร็วมาก (ไม่ต้องรอ DB)
- ข้อเสีย: ถ้า Redis ล่มก่อนเขียนลง DB → ข้อมูลหาย! (ไม่เหมาะกับข้อมูลสำคัญ)

### ปัญหาที่ต้องระวัง

**1. Stale Data (ข้อมูลเก่า)**

เกิดเมื่อข้อมูลใน DB เปลี่ยนแต่ Cache ยังไม่ถูกอัปเดต

```
t=0s   User A อ่าน tasks → Cache MISS → ดึงจาก DB → เก็บใน Cache (TTL=60s)
t=10s  User B แก้ไข task #5 → ลบ Cache (Invalidate)
t=10s  User A อ่านอีกครั้ง → Cache MISS → ดึง DB ใหม่ ✅

แต่ถ้าลืม Invalidate Cache ล่ะ?
t=10s  User B แก้ไข task #5 → เขียน DB ✅ แต่ไม่ลบ Cache ❌
t=11s  User C อ่าน tasks → Cache HIT → ได้ข้อมูลเก่า! 😱
```

วิธีแก้: Invalidate Cache ทุกครั้งที่เขียน + ตั้ง TTL สั้น

**2. Cache Stampede / Thundering Herd**

เกิดเมื่อ Cache หมดอายุ + มี 1,000 requests พร้อมกัน → ทุก Request ถาม DB พร้อมกัน → DB ล่ม

```
t=60s  Cache หมดอายุ (TTL expired)
t=60s  Request #1    → Cache MISS → Query DB
t=60s  Request #2    → Cache MISS → Query DB
...
t=60s  Request #1000 → Cache MISS → Query DB  ← DB ล่ม! 💀
```

วิธีแก้:
- Lock — ให้เฉพาะ Request แรกไป Query DB ที่เหลือรอ
- Random TTL — TTL = 60 + random(0-10) วินาที ไม่หมดพร้อมกัน
- Pre-warm — เติม Cache ก่อนหมดอายุ

**3. Cache Invalidation (ลบ Cache ถูกจุด)**

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

เมื่อสร้าง Task ใหม่ ต้องลบ Cache key ไหนบ้าง?
- `tasks:all` → ต้องลบ (รายการทั้งหมดเปลี่ยน)
- `tasks:stats` → ต้องลบ (สถิติเปลี่ยน)
- `tasks:5` → ไม่ต้อง (Task #5 ไม่ได้ถูกแก้)

วิธีจัดการ: ใช้ Key Pattern → ลบทุก key ที่ขึ้นต้นด้วย `tasks:*`

---

## Load Balancing

### Algorithms เปรียบเทียบ

| Algorithm | หลักการ | เหมาะกับ |
|---|---|---|
| Round-Robin | ส่ง Request ให้แต่ละ Server สลับกันวนไปเรื่อย ๆ | Request ที่ใช้เวลาใกล้เคียงกัน |
| Least Connections | ส่งไป Server ที่มี Active Connections น้อยที่สุด | Request ที่ใช้เวลาต่างกันมาก |
| IP Hash | ใช้ IP ของ Client เลือก Server (Client เดิม → Server เดิม) | ต้องการ Sticky Session |

### Vertical vs Horizontal Scaling

| | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
|---|---|---|
| วิธี | เพิ่ม CPU/RAM ให้ Server เดิม | เพิ่ม Server ใหม่เข้าระบบ |
| ข้อดี | ง่าย ไม่ต้องเปลี่ยน Architecture | ขยายได้ไม่มีขีดจำกัด |
| ข้อเสีย | มีขีดจำกัดของ Hardware | ต้องใช้ Load Balancer, ซับซ้อนขึ้น |

---

## โครงสร้างโปรเจค

```
engce301-termproject-week6-ntier-loadbalance/
├── docker-compose.yml      # Orchestrate ทุก service
├── nginx/
│   ├── nginx.conf          # Worker config
│   └── conf.d/default.conf # Upstream + Proxy rules
├── api/
│   ├── Dockerfile          # Build Node.js image
│   ├── server.js           # Entry point + Instance ID
│   └── src/
│       ├── config/         # DB + Redis connection
│       ├── routes/         # API endpoints
│       └── middleware/     # Error handler
├── database/
│   └── init.sql            # Schema + Sample data
└── frontend/
    └── index.html          # Static frontend
```

---

## วิธีรัน

```bash
# Start Stack (3 App Instances)
docker compose up -d --scale app=3 --build

# Check Status
docker ps

# Stop
docker compose down -v
```

---

## ผลการทดลอง

### Load Balancing (Round-Robin)

เรียก `GET /api/health` จำนวน 9 ครั้งติดต่อกัน:

| Request | Instance ID | DB | Redis |
|---|---|---|---|
| 1 | app-b2e1-xk4p | healthy | healthy |
| 2 | app-c84f-nq7r | healthy | healthy |
| 3 | app-5a1d-wj3m | healthy | healthy |
| 4 | app-b2e1-xk4p | healthy | healthy |
| 5 | app-c84f-nq7r | healthy | healthy |
| 6 | app-5a1d-wj3m | healthy | healthy |
| 7 | app-b2e1-xk4p | healthy | healthy |
| 8 | app-c84f-nq7r | healthy | healthy |
| 9 | app-5a1d-wj3m | healthy | healthy |

✅ Nginx กระจาย Request แบบ Round-Robin สมบูรณ์ (1-2-3-1-2-3-...) แต่ละ Instance รับ 3 requests เท่ากัน

### Redis Cache

เรียก `GET /api/tasks` ซ้ำ 5 ครั้ง:

```json
{
  "instanceId": "app-5a1d-wj3m",
  "cache": { "hits": 4, "misses": 1, "hitRate": "80%" }
}
```

✅ ครั้งแรก Cache MISS → ดึงจาก PostgreSQL → เก็บใน Redis ครั้งต่อไป Cache HIT ทั้งหมด

### Resource Usage

| Container | CPU% | Memory |
|---|---|---|
| taskboard-nginx | 0.00% | 5.12 MiB |
| app-1 | 0.01% | 19.44 MiB |
| app-2 | 0.00% | 20.11 MiB |
| app-3 | 0.01% | 19.78 MiB |
| taskboard-db | 0.06% | 44.32 MiB |
| taskboard-redis | 0.48% | 3.61 MiB |
| **Total** | **~0.56%** | **~112 MiB** |

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/health` | Health check + Instance ID + Cache stats |
| GET | `/api/tasks` | ดึง Tasks ทั้งหมด (มี Redis cache) |
| POST | `/api/tasks` | เพิ่ม Task ใหม่ |
| PUT | `/api/tasks/:id` | แก้ไข Task |
| DELETE | `/api/tasks/:id` | ลบ Task |

---

## สรุปสิ่งที่ได้เรียนรู้

1. **N-Tier แยกออกจากกันอย่างชัดเจน** — Nginx ไม่รู้จัก DB, App ไม่ expose port ออกนอก มี Nginx เป็นทางเข้าเดียว
2. **Docker Compose DNS** — ใช้ชื่อ `app` เป็น upstream Nginx จะ resolve เป็น IP ของทุก instance อัตโนมัติเมื่อ `--scale app=3`
3. **Redis ลด DB Load** — ครั้งแรก Miss ดึงจาก PostgreSQL แล้ว Cache ไว้ ครั้งต่อไปเป็น Hit ทั้งหมด
4. **Health Check** — `db` และ `redis` ต้อง healthy ก่อน App จึงจะ start ได้ ป้องกัน Race Condition
5. **Instance ID** — แต่ละ Container มี Random ID ทำให้พิสูจน์ Load Balancing ได้ว่า Request ไปไหน
6. **Caching Patterns มี Trade-offs ต่างกัน** — ควรเลือกให้เหมาะสมกับสถานการณ์
7. **ยิ่ง scale เยอะ ยิ่งใช้ทรัพยากรมากขึ้น** — แต่ละ instance ใช้ ~18 MiB