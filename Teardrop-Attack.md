# Teardrop Attack
 
| รายการ | รายละเอียด |
|---|---|
| **ผู้ให้นิยาม** | Akamai, Imperva |
| **แปลไทย** | Chat GPT, Claude |
| **ตัวอย่าง** | สถานการณ์โจมตี, ระบบที่เคยโดน, การป้องกัน |

---

## ผู้ให้นิยาม [Akamai](https://www.akamai.com/glossary/what-is-a-teardrop-attack)

- An attack in which the attacker sends crafted IP fragments with overlapping offsets and payload lengths to exploit a reassembly flaw, causing the target to malfunction or crash.
- A type of DoS attack that targets older operating systems which handled overlapping and oversized IP fragments incorrectly.

## ผู้ให้นิยาม [Imperva](https://www.imperva.com/learn/application-security/ip-fragmentation-attack-teardrop/)

- A form of IP fragmentation attack that targets packet reassembly by sending fragments with overlapping offsets, so parts of the packet get overwritten during reassembly.

---

## แปลไทย

Chat GPT

- Teardrop Attack คือ การโจมตีรูปแบบ DoS (Denial of Service) โดยผู้โจมตีส่งชิ้นส่วนข้อมูล IP (IP Fragments) ที่กำหนดค่า Offset และความยาวของข้อมูลให้ซ้อนทับกันโดยเจตนา
- เป็นการโจมตีที่มุ่งใช้ประโยชน์จากช่องโหว่ในกระบวนการประกอบชิ้นส่วน IP Packet กลับเข้าด้วยกัน (Reassembly) ทำให้ข้อมูลบางส่วนทับซ้อนหรือถูกเขียนทับอย่างไม่ถูกต้อง
- การโจมตีนี้อาจทำให้ระบบปฏิบัติการที่มีช่องโหว่ทำงานผิดพลาด ประมวลผลไม่ได้ เครื่องค้าง หรือหยุดทำงาน ส่งผลให้ผู้ใช้งานไม่สามารถเข้าถึงระบบหรือบริการได้ตามปกติ

Claude

- การโจมตีที่ผู้โจมตีส่ง IP fragment ซึ่งตั้งค่า offset และความยาว payload ให้ซ้อนทับกันโดยตั้งใจ เพื่อใช้ช่องโหว่ในขั้นตอนประกอบ packet ทำให้เครื่องเป้าหมายทำงานผิดพลาดหรือล่ม
- การโจมตีแบบ DoS ที่มุ่งเป้าไปที่ระบบปฏิบัติการรุ่นเก่า ซึ่งจัดการ fragment ที่ซ้อนทับหรือมีขนาดผิดปกติไม่ถูกต้อง
- การโจมตีแบบ IP fragmentation ที่เล่นกับขั้นตอน reassembly โดยส่ง fragment ที่ offset ซ้อนกัน ทำให้บางส่วนของ packet ถูกเขียนทับตอนประกอบกลับ

---

## ตัวอย่าง

- **สถานการณ์โจมตี:** ผู้โจมตีส่ง fragment ชิ้นที่ 1 ครอบคลุม byte 0–36 แล้วส่งชิ้นที่ 2 ที่ตั้ง offset เริ่มที่ byte 24 (ซ้อนกัน) ระบบเก่าคำนวณขนาดที่ต้อง copy ผิดจน memory เสียหายและเครื่องค้างหรือ Blue Screen
- **ระบบที่เคยโดน:** Windows 3.1x, Windows 95, Windows NT และ Linux kernel รุ่นเก่าก่อนแพตช์ ส่วนระบบปัจจุบันไม่โดนแล้ว
- **การป้องกัน (Patch Management):** อัปเดต OS ให้ทันสมัยอยู่เสมอ ซึ่งแก้ที่ต้นเหตุ
- **การป้องกัน (Firewall/IPS Policy):** ตั้งกฎให้ drop fragment ที่ซ้อนทับ เล็กผิดปกติ หรือมี flag ผิดปกติ
