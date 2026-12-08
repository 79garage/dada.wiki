# Dada Wiki

![Dada workflow: plan, code, verify](https://github.com/user-attachments/assets/d7a3e983-45c7-44fa-8a0a-eb90c20d9001)

[English](#english) · [ภาษาไทย](#thai)

## English

**Plan the change. Run the checks it needs. Show what passed.**

Dada is a set of workflows for AI coding assistants such as Codex, Claude Code, and Cursor. It helps you settle important decisions up front, choose tests based on what changed, and see what was verified before calling the work done.

### Start here

- **[Install Dada and try your first task](https://github.com/79garage/dada#install-for-codex)** · Setup instructions and example prompts.
- **[See what’s new](https://github.com/79garage/dada/releases/latest)** · The latest release and what changed.
- **[Report a problem or suggest an improvement](https://github.com/79garage/dada/issues)** · Include the assistant you used, your Dada version, and what happened.

### How Dada chooses checks

A version bump and a change to who can access company data call for different checks. Dada reviews what changed and what the project requires. If the project or CI requires the full test suite, that requirement still applies.

For changes to company access rules, check that the API rejects a request from another company and that the stored data stays unchanged.

---

## Thai

**ตกลงก่อนแก้ เลือกเทสต์ให้ตรงงาน แล้วบอกว่าตรวจอะไรผ่าน**

Dada คือชุดขั้นตอนการทำงานสำหรับผู้ช่วยเขียนโค้ด AI เช่น Codex, Claude Code และ Cursor ช่วยรวบคำถามสำคัญไว้ก่อนเริ่มแก้ เลือกเทสต์จากสิ่งที่เปลี่ยน และบอกว่าตรวจอะไรผ่านหรือยังตรวจไม่ได้ก่อนปิดงาน

### เริ่มใช้งาน

- **[ติดตั้งและลองงานแรก](https://github.com/79garage/dada/blob/main/README.th.md)** · คู่มือภาษาไทยพร้อมตัวอย่างคำสั่งที่ใช้เริ่มงานได้เลย
- **[ดูรุ่นล่าสุด](https://github.com/79garage/dada/releases/latest)** · อ่านว่ารุ่นนี้เพิ่มหรือแก้อะไร
- **[แจ้งปัญหาหรือเสนอไอเดีย](https://github.com/79garage/dada/issues)** · ระบุผู้ช่วย AI ที่ใช้ รุ่นของ Dada และสิ่งที่เกิดขึ้น

### Dada เลือกเทสต์อย่างไร

ถ้าแก้แค่เลขเวอร์ชัน Dada จะดูว่าส่วนที่เปลี่ยนกระทบอะไรและโครงการกำหนดให้ตรวจแบบไหน ถ้าโครงการหรือ CI กำหนดให้รันเทสต์เต็มชุด ก็ยังต้องรันตามเกณฑ์นั้น

ถ้าแก้กฎการเข้าถึงข้อมูลบริษัท ให้ตรวจว่า API ปฏิเสธคำขอจากอีกบริษัท และข้อมูลที่บันทึกไว้ยังเหมือนเดิม

---

ติดตามเดโมภาษาไทยและเรื่องเบื้องหลังการพัฒนาได้ที่ [Hi Tech Updates](https://www.facebook.com/hi.tech.updates)
