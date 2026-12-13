# Dada Wiki

![Dada workflow: plan, code, verify](https://github.com/user-attachments/assets/d7a3e983-45c7-44fa-8a0a-eb90c20d9001)

[English](#english) · [ภาษาไทย](#thai)

## English

**Start with one Dada skill.** In OpenBot, ask the new agent to install and enable `dada` from the shared library and use it automatically for software work. Then try “Review the latest change and show a failing example without editing files.”

Dada checks what already works before adding code. For a focused review, try “Find temporary fixes and show which ones have no trigger for revisiting them. Leave files unchanged.” The [review guide](https://github.com/79garage/dada/blob/main/standalone/dada/references/review.md) comes with the skill.

### Start here

- **[Download dada-0.0.3.zip](https://github.com/79garage/dada/releases/download/skill-v0.0.3/dada-0.0.3.zip)** · Verify the [SHA-256](https://github.com/79garage/dada/releases/download/skill-v0.0.3/dada-0.0.3.zip.sha256) before extracting. The setup helper can back up and upgrade an unmodified 0.0.1 or 0.0.2 installation.
- **[Install the standalone skill](https://github.com/79garage/dada/tree/main/standalone)** · Setup, optional local tools and rollback.
- **[Existing plugin users](https://github.com/79garage/dada/blob/main/PLUGIN.md)** · Multi-skill commands and hooks.
- **[See what’s new](https://github.com/79garage/dada/releases/latest)** · The latest release and what changed.
- **[Report a problem or suggest an improvement](https://github.com/79garage/dada/issues)** · Include the assistant you used, your Dada version, and what happened.

### Choosing tests

[See how Dada chooses tests](https://github.com/79garage/dada/wiki/Choosing-Tests#english) for a version bump, an access-rule change, or work that uses a database.

---

## Thai

**เริ่มด้วยสกิลเดียว** ใน OpenBot ที่มีสกิลกลางแล้ว ให้พิมพ์ “ติดตั้งและเปิดใช้สกิล dada จากคลังกลางให้ตัวเอง ตั้งให้ใช้กับงานโค้ดอัตโนมัติในพื้นที่ของ Agent นี้” จากนั้นลองสั่ง “ตรวจโค้ดที่เปลี่ยนล่าสุด บอกบรรทัดและตัวอย่างที่ผิด ห้ามแก้ไฟล์”

Dada ตรวจว่าระบบเดิมทำอะไรได้แล้วบ้างก่อนเพิ่มโค้ด ลองสั่งว่า “หาจุดที่แก้ไว้ชั่วคราว บอกว่าจุดไหนยังไม่มีเงื่อนไขให้กลับมาแก้ ห้ามแก้ไฟล์” [เกณฑ์รีวิว](https://github.com/79garage/dada/blob/main/standalone/dada/references/review.md)อยู่ในสกิลเดียวกัน

### เริ่มใช้งาน

- **[ดาวน์โหลด dada-0.0.3.zip](https://github.com/79garage/dada/releases/download/skill-v0.0.3/dada-0.0.3.zip)** · ตรวจ[ค่า SHA-256](https://github.com/79garage/dada/releases/download/skill-v0.0.3/dada-0.0.3.zip.sha256) ก่อนแตกไฟล์ ตัวช่วยติดตั้งสำรองและอัปเกรดจากรุ่น 0.0.1 หรือ 0.0.2 ที่ยังไม่ได้แก้ไขได้
- **[ติดตั้งสกิลเดียว](https://github.com/79garage/dada/blob/main/standalone/README.md#thai)** · วิธีเริ่มใช้ เครื่องมือเสริม และการย้อนรุ่น
- **[คู่มือปลั๊กอินเดิม](https://github.com/79garage/dada/blob/main/PLUGIN.th.md)** · สำหรับผู้ใช้ชุดหลายสกิล
- **[ดูรุ่นล่าสุด](https://github.com/79garage/dada/releases/latest)** · อ่านว่ารุ่นนี้เพิ่มหรือแก้อะไร
- **[แจ้งปัญหาหรือเสนอไอเดีย](https://github.com/79garage/dada/issues)** · ระบุผู้ช่วย AI ที่ใช้ รุ่นของ Dada และสิ่งที่เกิดขึ้น

### เลือกเทสต์ตามสิ่งที่เปลี่ยน

[ดูตัวอย่างการเลือกเทสต์](https://github.com/79garage/dada/wiki/Choosing-Tests#thai) เมื่อเปลี่ยนเลขรุ่น แก้กฎการเข้าถึงข้อมูล หรือทำงานที่ใช้ฐานข้อมูล

---

ติดตามเดโมภาษาไทยและเรื่องเบื้องหลังการพัฒนาได้ที่ [Hi Tech Updates](https://www.facebook.com/hi.tech.updates)
