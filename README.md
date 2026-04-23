# Data Engineering Knowledge Base

> คู่มือฉบับสมบูรณ์สำหรับ Data Engineering — TH8 Decision Intelligence · 2026

## 📚 เนื้อหา (เรียงตามลำดับการเรียนรู้)

| # | หัวข้อ | ระดับ | เนื้อหาหลัก |
|---|--------|-------|-------------|
| [01](01-lifecycle-overview.html) | Data Engineering Lifecycle — Overview | Beginner | Lifecycle ครบทุก layer, E-Commerce examples, Failure modes |
| [02](02-lifecycle-deep.html) | Data Engineering Lifecycle — Deep Dive | Intermediate | Tools จริง, Business logic, Orchestration, AI/ML workflows |
| [03](03-toolstack.html) | Toolstack — POC to Production | Practical | POC vs Prod tools, Cost estimate, Migration timeline 3 phases |
| [04](04-dw-theory.html) | DW Architecture Theory | Theory | 9 architectures, Timeline 1990–2026, Decision guide |
| [05](05-dw-architectures.html) | DW Architectures Deep Guide | Intermediate | Inmon, Kimball, Data Vault, Medallion — code examples |
| [06](06-edw-datamart.html) | EDW → Data Mart Design | Advanced | View vs Table, Star Schema, Conformed Dims, dbt patterns |

## 🚀 วิธี Deploy บน GitHub Pages

```bash
# 1. สร้าง repo ใหม่บน GitHub (ชื่ออะไรก็ได้ เช่น data-engineering-kb)
# 2. Clone และ copy ไฟล์ทั้งหมดเข้าไป
git clone https://github.com/YOUR_USERNAME/data-engineering-kb.git
cp -r * data-engineering-kb/
cd data-engineering-kb
git add .
git commit -m "Initial knowledge base"
git push origin main

# 3. ไปที่ Settings → Pages → Source: Deploy from branch → main → / (root)
# 4. รอ 1-2 นาที เข้าได้ที่ https://YOUR_USERNAME.github.io/data-engineering-kb/
```

## 📂 Structure

```
/
├── index.html                    ← Homepage + navigation
├── 01-lifecycle-overview.html    ← Part 1: Lifecycle overview
├── 02-lifecycle-deep.html        ← Part 1: Deep dive
├── 03-toolstack.html             ← Part 2: Tools POC→Production
├── 04-dw-theory.html             ← Part 3: Architecture theory
├── 05-dw-architectures.html      ← Part 3: Architecture deep guide
├── 06-edw-datamart.html          ← Part 3: EDW → Data Mart design
└── README.md                     ← This file
```

## 🎯 เหมาะสำหรับ

- Data Engineers ที่ต้องการ reference ครบในที่เดียว
- Data Architects ที่กำลังออกแบบ architecture สำหรับองค์กร
- Engineering Managers ที่ต้องการ onboard team ใหม่
- Business Analysts ที่ต้องการเข้าใจ data ecosystem

---

Built with ❤️ by **TH8 Decision Intelligence** · Bangkok, Thailand
