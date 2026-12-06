# Lab 02 — Personal Smart Campus Assistant (ส่งรายบุคคล)

| | |
|---|---|
| ชื่อ-นามสกุล | กฤษณพล วรสุวัตรธนากุล |
| รหัสนักศึกษา | 67160314 |
| แผนภาพ Architecture | `Lab02_Architecture_67160314.png` (อยู่ที่โฟลเดอร์หลักของ repo) |

> หมายเหตุ: โค้ด Task A–C ทำเป็นงานคู่ตามที่มอบหมายไว้ตอนแรก ต่อมาอาจารย์ให้ส่งแยกรายบุคคล แผนภาพ architecture และ README ฉบับนี้ทำแยกเอง

---

## 1. ติดตั้งและรันระบบ

ติดตั้งครั้งแรกที่โฟลเดอร์หลักของแล็บ (ตัวอย่างนี้ใช้ Windows PowerShell)

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r 03_Starter_Code\requirements.txt -r 04_Mock_Services\requirements.txt
```

จากนั้นเปิด 3 terminal (activate `.venv` ทุกหน้าต่าง) แล้วรันตามลำดับ

| Terminal | โฟลเดอร์ | คำสั่ง | พอร์ต |
|---|---|---|---|
| 1 | `04_Mock_Services` | `python schedule_service.py` | 8001 |
| 2 | `04_Mock_Services` | `python room_service.py` | 8002 |
| 3 | `03_Starter_Code` | `python main.py` | 7860 → เปิด `http://127.0.0.1:7860` |

รันชุดทดสอบด้วย `python -m pytest -v` จากโฟลเดอร์ `03_Starter_Code` (pytest เปิด mock services ของตัวเองที่พอร์ต 18001/18002 จึงไม่ชนกับ service ที่เปิดค้างไว้)

## 2. งานที่ทำ

| Task | ไฟล์ | สิ่งที่เขียน |
|---|---|---|
| A | `api_clients.py` | `get_schedule()` และ `get_available_rooms()` ยิง HTTP GET พร้อม query parameters และ `timeout=config.REQUEST_TIMEOUT` ถ้าเชื่อมต่อไม่ได้จะ raise `connection_error(...)` ถ้า status ไม่ใช่ 200 จะ raise `error_from_response(...)` และถ้า body ไม่ใช่ JSON จะ raise `ApiError` |
| B | `integration_controller.py` | `find_last_class_end()` หาเวลาเลิกเรียนช้าสุด, `compute_search_interval()` ตั้งช่วงค้นหา 120 นาทีหลังเลิกเรียนโดยไม่เกิน 20:00 และคืน `None` ถ้าเหลือไม่ถึง 30 นาที, `handle_integrated()` ต่อทั้งสองระบบเข้าด้วยกันและตอบกรณีไม่มีคาบหรือเหลือเวลาน้อย |
| C | `intent_router.py` | `route_intent()` แบบ rule-based ตรวจ `integrated` ก่อน `room` และ `schedule` เพราะคำถามแบบรวมก็มีคำว่า "ห้อง/ว่าง" อยู่ด้วย ข้อความว่างหรือไม่เข้าเงื่อนไขใดจะได้ `unknown` |

ไม่ได้แก้ `main.py`, `config.py`, mock services และไฟล์ใน `tests/` ส่วนเสริม Gemini ไม่ได้เปิดใช้ (รายละเอียดอยู่ในข้อ 7)

## 3. ผลการทดสอบ

- `python -m pytest -v` ผ่าน 51 tests ภาพผลอยู่ที่ `screenshots/01_pytest.png`
- `screenshots/02_ui_integrated.png` แสดงคำถามแบบรวมระบบของ student `65010001` ซึ่งเรียนเสร็จ 15:00 ระบบค้นช่วง 15:00–17:00 แล้วพบห้องว่าง 6 ห้อง
- `screenshots/03_ui_error.png` แสดงรหัส `65099999` ที่ไม่มีในระบบ UI ขึ้นข้อความแจ้งข้อผิดพลาดเป็นภาษาไทยและแอปไม่ล่ม

## 4. Architecture

แผนภาพเรียงจากบนลงล่าง: ผู้ใช้ → Gradio UI → Integration Controller → REST API Clients → Schedule Service (:8001) / Room Service (:8002) → ข้อมูล JSON ของแต่ละ service

- Controller เป็นตัวกลาง: รับคำถามจาก UI ผ่าน `answer()` แล้วส่งให้ Intent Router จำแนก intent (Gemini Router เป็นส่วนเสริม ใช้ไม่ได้ก็ fallback กลับมาใช้ rule)
- `config.py` เก็บ URL, timeout และเวลาเปิด-ปิดที่ใช้คำนวณช่วงค้นหา
- ด้านล่างของภาพสรุปลำดับการทำงานของคำถามแบบรวมระบบ

UI ไม่ติดต่อ service โดยตรง การเรียก HTTP ทั้งหมดผ่าน `api_clients.py` จุดเดียว เวลา service เปลี่ยนพอร์ตหรือ error format จึงแก้แค่ที่เดียว

## 5. ลำดับการทำงานของคำถามแบบรวมระบบ

1. UI เรียก `answer(student_id, question, mode)` ใน Integration Controller
2. Controller ส่งคำถามให้ `route()` ซึ่งได้ผลเป็น `integrated` เพราะมีทั้งคำว่า "เรียนเสร็จ" และ "ห้อง…ว่าง"
3. Controller เรียก `get_schedule(student_id, "2026-12-02")` → Schedule Service คืน `classes[]` ของวันพุธ
4. `find_last_class_end()` ได้ 15:00 จากนั้น `compute_search_interval()` ได้ช่วง 15:00–17:00 (ไม่เกินเวลาปิด 20:00 และยาวเกิน 30 นาที)
5. Controller เรียก `get_available_rooms("2026-12-02", "15:00", "17:00")` → Room Service คืนห้องที่ว่างตลอดช่วง
6. Controller รวมเวลาเลิกเรียนกับรายชื่อห้องเป็นข้อความเดียวแล้วส่งกลับไปแสดงที่ UI

## 6. คำตอบคำถามจาก API exploration

**(ก) แต่ละ API รับอะไรและคืนอะไร**
Schedule Service (`GET /api/schedule`) รับ `student_id` และ `date` (ถ้าไม่ส่ง date จะได้ตารางทุกวัน) คืนข้อมูลนักศึกษา (`student.name`), วัน (`day`), รายการคาบ `classes[]` ที่มี start / end / course_code / course_name / room และจำนวน `count` ถ้าไม่พบรหัสจะตอบ 404 พร้อม `detail.message`
Room Service (`GET /api/rooms/available`) รับ `date`, `start`, `end` แล้วคืนเฉพาะห้องที่ไม่มีการจองทับช่วงเวลานั้น ในรูป `rooms[]` (room_id / building / capacity) พร้อม `count` การจองที่แค่ชนขอบเวลาพอดีไม่นับว่าทับ

**(ข) ทำไมต้องใช้ทั้งสองระบบ**
คำถาม "หลังเรียนเสร็จมีห้องว่างไหม" ต้องรู้ก่อนว่าเลิกเรียนกี่โมง ข้อมูลนี้มีอยู่ใน Schedule Service เท่านั้น ส่วนข้อมูลห้องว่างอยู่ใน Room Service ซึ่งไม่รู้ว่านักศึกษาคนนี้เรียนถึงกี่โมง ทั้งสองระบบแยกกันและไม่คุยกันเอง Integration Controller จึงต้องเอาผลจากระบบแรกมาคำนวณช่วงเวลา แล้วใช้เป็น input ของระบบที่สอง

## 7. ปัญหาที่เจอ / ส่วนเสริม

- **pip บน Windows อ่าน `requirements.txt` ไม่ได้**: คอมเมนต์ภาษาไทยในไฟล์ทำให้ pip ที่ใช้ system encoding เดิมของ Windows อ่านพัง จึงเปลี่ยนเฉพาะบรรทัดคอมเมนต์เป็นภาษาอังกฤษ (ASCII) โดยไม่แตะรายการแพ็กเกจ
- **Gemini (ไม่บังคับ)**: ไม่ได้เปิดใช้ ระบบใช้ Rule-Based Router เป็นหลัก ถ้าเลือกโหมด gemini แต่ไม่มี API key ระบบจะ fallback กลับมาใช้ rule เอง และ test ของส่วนนี้ผ่านโดยไม่ต้องมีคีย์
