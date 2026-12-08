[Home](https://github.com/79garage/dada/wiki) · [English](#english) · [ภาษาไทย](#thai)

![One code change branching into targeted and broader checks](https://github.com/user-attachments/assets/e5328158-dabf-4cbc-af26-cdac9784a6be)

## English

Choose checks based on what changed, what could break, and what the project requires. Write down what would prove the change works before you start.

| Change | What to check |
| --- | --- |
| Version number only | Inspect the diff and check version consistency. Run any required release checks. |
| Company access rules | Confirm the API denies a request from another company, and confirm stored data is unchanged. |
| Database-backed change | Run a representative check first to confirm the database, permissions, and seed data are right. Then run the checks the change requires. |

If CI or the project requires a full suite, run it. Record the tested commit, commands, and test environment. Reuse earlier evidence only when it still covers the change. If setup blocks a test, say what you could not verify.

## Thai

เลือกเทสต์จากโค้ดที่เปลี่ยน สิ่งที่อาจได้รับผลกระทบ และข้อกำหนดของโปรเจกต์ ระบุก่อนลงมือว่าต้องเห็นผลอะไรจึงจะถือว่างานผ่าน

| สิ่งที่เปลี่ยน | สิ่งที่ควรตรวจ |
| --- | --- |
| เลขเวอร์ชันอย่างเดียว | ดูส่วนต่าง ตรวจว่าเลขรุ่นตรงกัน และรันการตรวจที่ขั้นตอนออกรุ่นกำหนด |
| กฎการเข้าถึงข้อมูลบริษัท | ตรวจว่า API ปฏิเสธคำขอจากอีกบริษัท และข้อมูลที่บันทึกไว้ยังเหมือนเดิม |
| งานที่ใช้ฐานข้อมูล | รันเทสต์ตัวแทนเพื่อเช็กฐานข้อมูล สิทธิ์ และข้อมูลตั้งต้นก่อน แล้วจึงรันเทสต์ที่งานต้องใช้ |

ถ้า CI หรือโปรเจกต์กำหนดให้รันชุดเต็ม ให้รันตามนั้น บันทึกคอมมิตที่ตรวจ คำสั่ง และสภาพทดสอบ ใช้ผลเดิมได้เมื่อยังครอบคลุมส่วนที่เปลี่ยน ถ้าสภาพทดสอบขวาง ให้ระบุว่าส่วนไหนยังยืนยันไม่ได้

[Verification rules in the Dada repository](https://github.com/79garage/dada/blob/main/skills/dada-go/verification.md)
