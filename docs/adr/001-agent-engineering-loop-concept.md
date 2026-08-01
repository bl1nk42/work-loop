# แนวคิด: AI Engineering Loop
> เปลี่ยน AI จาก "ผู้ช่วยอัจฉริยะ" ให้กลายเป็น "พนักงานเฉพาะทาง"

---

# ปัญหาของ AI ปัจจุบัน

หลายคนพยายามให้ AI ตัวเดียวทำทุกอย่าง

- วิเคราะห์
- วางแผน
- เขียนโค้ด
- รีวิว
- ตัดสินใจ
- จัดการโปรเจกต์

ผลคือ AI ต้องเดาเจตนาของมนุษย์อยู่ตลอด

เช่น

- ควรใช้ Framework ไหน
- ควรแยก Service หรือไม่
- ควรเปลี่ยน Architecture หรือไม่
- ควรสร้างไฟล์อะไรเพิ่ม

สุดท้าย AI จะเริ่ม Over Engineering
และเริ่มตัดสินใจแทนเจ้าของโปรเจกต์

---

# แนวคิดใหม่

แทนที่จะมี AI ตัวเดียว

ให้แบ่งออกเป็น "ตำแหน่งงาน"

เหมือนบริษัทจริง

ทุกคนมีหน้าที่เล็กมาก

ทุกคนมีสิทธิ์ตัดสินใจ
แต่ตัดสินใจได้เฉพาะในขอบเขตของตัวเอง

ไม่มีใครเป็นหัวหน้าของอีกคน

คนเดียวที่ตัดสินใจภาพใหญ่คือ Human

---

# หลักการสำคัญ

Human
↓

Decision

↓

Workflow

↓

Implementation

↓

Verification

↓

Knowledge

ทุกอย่างวนเป็น Loop

---

# Agent A — Software Engineer

หน้าที่

เขียนโค้ดตาม ADR และ Issue

สิทธิ์ตัดสินใจ

- ตั้งชื่อฟังก์ชัน
- แยกไฟล์
- Refactor ภายใน
- Interface ภายในที่ไม่ขัด ADR

ไม่มีสิทธิ์

- เปลี่ยน Architecture
- เปลี่ยน Requirement
- เพิ่ม Feature

Input

- Issue
- ADR
- Prompt

Output

- Code
- Test
- Summary
- Pull Request

ตัวอย่างเครื่องมือ

- Codex CLI
- Claude Code
- OpenCode

เปรียบเทียบ

เหมือน Programmer ในทีม

---

# Agent B — Librarian

หน้าที่

ดูแลคลังความรู้

สิทธิ์ตัดสินใจ

- จัดหมวดหมู่
- ค้นหา
- เชื่อมโยงข้อมูล

ไม่มีสิทธิ์

- สร้างความรู้ใหม่
- ลบความรู้
- ตัดสินใจว่าอะไรควรเก็บ

Input

เอกสารที่ Human สั่งให้เก็บ

Output

คลังความรู้ที่ค้นหาได้

ตัวอย่างเครื่องมือ

NotebookLM

เปรียบเทียบ

เหมือนบรรณารักษ์

หนังสือจะเข้าหรือออก
เจ้าของห้องสมุดเป็นคนสั่ง

---

# Agent C — Project Coordinator

หน้าที่

ดูแล Workflow

สิทธิ์ตัดสินใจ

- Label
- Priority
- Dependency
- Workflow
- Status

ไม่มีสิทธิ์

- แก้ Code
- เปลี่ยน ADR

Input

Issue

Output

Workflow ที่เป็นระเบียบ

ตัวอย่างเครื่องมือ

Linear Agent

เปรียบเทียบ

เหมือน Project Coordinator

---

# Agent D — Decision Assistant

หน้าที่

ช่วย Human คิด

คุยจนตกผลึก

แล้วเขียน ADR

สิทธิ์ตัดสินใจ

ไม่มี

ทุกการตัดสินใจเป็นของ Human

D มีหน้าที่เรียบเรียงให้เป็นเอกสาร

Input

Idea

Problem

Requirement

Output

ADR

ตัวอย่างเครื่องมือ

ChatGPT Mobile

Claude Mobile

เปรียบเทียบ

เหมือน Architect Assistant

---

# Agent E — ADR Verifier

หน้าที่

ตรวจว่าผลงานของ A

ตรงกับ ADR หรือไม่

หน้าที่มีเพียง

1.

อ่าน ADR

↓

สร้าง Prompt สำหรับ A

2.

A ส่งงานกลับ

↓

ตรวจว่า

งานตรง ADR หรือไม่

3.

อัปเดตผล Verification

เช่น

- Verified
- Failed
- Paused

ไม่มีสิทธิ์

- Review Code
- เปลี่ยน ADR
- สร้าง Feature

ตัวอย่างเครื่องมือ

KiloCode

เปรียบเทียบ

เหมือน Gate ตรวจมาตรฐาน

---

# Human

มีหน้าที่เดียว

"ตัดสินใจ"

เช่น

- จะทำ Feature นี้ไหม
- Architecture แบบไหนดี
- จะเก็บความรู้นี้ไหม
- จะยกเลิกงานไหม

AI ไม่มีสิทธิ์ตัดสินใจแทน

---

# ทำไมต้องแบ่งแบบนี้

เพราะ AI เก่ง

แต่ชอบเดา

เมื่อเดา

จะเริ่ม

- Over Engineering
- เพิ่ม Scope
- เปลี่ยน Design
- เปลี่ยน Architecture

ทั้งที่ไม่มีใครสั่ง

ดังนั้น

แทนที่จะทำให้ AI ฉลาดขึ้น

ให้ทำให้ AI

"มีสิทธิ์น้อยลง"

แต่เก่งขึ้นในงานของตัวเอง

---

# การเชื่อมต่อ

AI ไม่คุยกันเอง

AI ไม่ถือ Secret

AI ไม่เรียก API ของอีกตัว

AI ไม่เป็น Infrastructure

ใช้เครื่องมือที่มีอยู่แล้ว

เช่น

- GitHub
- Linear
- NotebookLM
- KiloCode

เชื่อมกันด้วย

- Webhook
- GitHub Actions
- Linear App

AI เป็นเพียง Worker

---

# ตัวอย่างการทำงาน

Human

↓

คุยกับ D

↓

ได้ ADR

↓

E อ่าน ADR

↓

สร้าง Prompt

↓

C สร้าง Issue

↓

A รับ Issue

↓

เขียน Code

↓

Push

↓

GitHub Action

↓

Webhook

↓

E ตรวจ

↓

ผ่าน

↓

C เปลี่ยน Status

↓

Human Review

---

# ข้อดี

- AI ไม่เดา Requirement
- AI ไม่เปลี่ยน Architecture เอง
- เปลี่ยนเครื่องมือได้ง่าย
- ทุก Agent เปลี่ยนแทนกันได้
- ไม่มี Backend ขนาดใหญ่
- ไม่มี AI ตัวกลาง
- ใช้ SaaS ที่มีอยู่แล้ว

---

# แนวคิดสำคัญที่สุด

AI ไม่ใช่หัวหน้าทีม

AI ไม่ใช่คนออกแบบระบบ

AI ไม่ใช่ผู้จัดการโครงการ

AI เป็น "พนักงานเฉพาะทาง"

ส่วน Human คือผู้ตัดสินใจทั้งหมด

ยิ่ง AI มีขอบเขตเล็กเท่าไร

ความแม่นยำจะยิ่งสูง

และระบบจะยิ่งควบคุมได้ง่าย