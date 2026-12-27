# Privacy Policy — JangYod (แจ้งยอด)

**Last updated:** December 27, 2026  
**Developer:** SBSW (SoftwareBySatapat)  
**Package Name:** `com.satapat.qrtablet`  
**Contact:** https://www.facebook.com/ArmSatapat

---

## 1. ข้อมูลที่แอปเข้าถึงและการใช้งาน (Data We Access & How We Use It)

**JangYod (แจ้งยอด)** เป็นแอปแสดง QR Code รับเงินและประกาศเสียงยอดเงินเข้าแบบ Offline สำหรับร้านค้า แอปให้ความสำคัญกับความเป็นส่วนตัวและเก็บข้อมูลไว้บนเครื่องของคุณเป็นหลัก

### 1.1 สิทธิ์อ่านการแจ้งเตือน (`Notification Access / BIND_NOTIFICATION_LISTENER_SERVICE`) — *ทางเลือก (Optional)*
- **วัตถุประสงค์:** ใช้เพื่อตรวจจับการแจ้งเตือน **เงินเข้า** จากแอปธนาคารที่คุณเลือกเปิดใช้งานด้วยตนเองเท่านั้น เพื่อประกาศเสียงยอดเงินเข้าและบันทึกประวัติยอดขายภายในเครื่องของคุณ
- **ขอบเขต:** แอปจะกรองเฉพาะแจ้งเตือนจากแอปธนาคารที่ผู้ใช้เลือก และในกรณี LINE จะรับเฉพาะบัญชีทางการ (Official Account) ของธนาคารและปฏิเสธแชทส่วนตัว/แชทกลุ่มทั้งหมด
- **การจัดเก็บและส่งต่อ:** แอป **ไม่เก็บบันทึกและไม่ส่งเนื้อหาแชท ข้อความส่วนตัว หรือข้อมูลแจ้งเตือนอื่น ๆ ไปยังเซิร์ฟเวอร์ของนักพัฒนา**
- กรณีผู้ใช้ตั้งค่าส่งยอดจากมือถือไปยังแท็บเล็ตของตนเอง แอปจะส่งข้อมูลยอดเงินผ่านเครือข่าย Wi-Fi ภายในร้าน (LAN) หรือช่อง `ntfy.sh` ที่ผู้ใช้เป็นผู้กำหนดเองเท่านั้น

### 1.2 ข้อมูลที่เก็บไว้ในเครื่อง (Local On-Device Storage)
- การตั้งค่าร้านค้า (ชื่อร้าน, โลโก้ร้าน, เลขพร้อมเพย์ หรือรูป QR ที่ผู้ใช้อัปโหลด), ประวัติยอดรับเงิน (SQLite), และรหัส PIN ถูกเก็บไว้ภายในเครื่องของคุณเท่านั้น
- ผู้ใช้สามารถลบประวัติยอดขาย ลบโลโก้ หรือถอนการติดตั้งแอปเพื่อลบข้อมูลทั้งหมดได้ทุกเมื่อ

### 1.3 การเชื่อมต่ออินเทอร์เน็ต (Network Usage)
- **เสียงพูดแจ้งยอด:** ทำงานแบบ **Offline 100%** ไม่มีการส่งข้อมูลเสียงออกภายนอก
- **การตรวจสอบสิทธิ์การใช้งาน (License / Trial):** แอปอาจส่งรหัสเครื่องที่ถูกแฮชแบบทางเดียว (`Device ID` รูปแบบ `QRT-XXXX-XXXX`) เพื่อตรวจสอบสถานะสิทธิ์การใช้งาน (โดยไม่ระบุตัวตน ชื่อ หรือเบอร์โทรศัพท์ของผู้ใช้)
- **การซื้อในแอป (Google Play Billing):** การชำระเงินบน Google Play ดำเนินการโดย Google Play โดยตรง แอปไม่ได้รับหรือจัดเก็บข้อมูลบัตรเครดิต/เดบิตของผู้ใช้

---

## 2. การแบ่งปันข้อมูลกับบุคคลที่สาม (Data Sharing)
- เรา **ไม่ขาย ไม่ให้เช่า และไม่เปิดเผยข้อมูลส่วนบุคคลหรือข้อมูลธุรกรรมของคุณ** ให้กับบุคคลที่สามหรือเครือข่ายโฆษณาใด ๆ

---

## 3. สิทธิ์การใช้งานที่เกี่ยวข้อง (Permissions Summary)
- **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`):** อ่านเฉพาะแจ้งเตือนเงินเข้าจากธนาคารที่ผู้ใช้เลือก เพื่อพูดประกาศยอด (ผู้ใช้ต้องเปิดเองและปิดได้ทุกเมื่อ)
- **Foreground Service (`FOREGROUND_SERVICE_DATA_SYNC`) & Wake Lock:** เพื่อให้แอปสามารถรับยอดผ่าน Wi-Fi ร้านและพูดแจ้งเตือนได้อย่างต่อเนื่องแม้พับหน้าจอ
- **Boot Completed (`RECEIVE_BOOT_COMPLETED`):** เพื่อเปิดแอปอัตโนมัติบนแท็บเล็ตหน้าร้านเมื่อเปิดเครื่อง
- **Internet / Wi-Fi State:** สำหรับเชื่อมต่อระหว่างมือถือและแท็บเล็ตใน Wi-Fi ร้าน และตรวจสอบสิทธิ์การใช้งาน

---

## 4. ความปลอดภัยและการลบข้อมูล (Security & Data Deletion)
- ข้อมูลประวัติยอดขายและไฟล์ภาพทั้งหมดอยู่ในพื้นที่ส่วนตัวของแอปบนเครื่องของคุณ คุณสามารถกดปุ่ม **"ล้าง"** ในหน้าประวัติยอด หรือถอนการติดตั้งแอปเพื่อลบข้อมูลทั้งหมดออกจากเครื่องได้ทันที
- หากต้องการสอบถามเกี่ยวกับนโยบายความเป็นส่วนตัวหรือขอความช่วยเหลือ สามารถติดต่อผู้พัฒนาได้ที่: https://www.facebook.com/ArmSatapat

---

## Summary (English)
JangYod processes bank payment notifications locally on your device solely to announce incoming payment amounts via offline voice synthesis and record your shop's local sales history. Notification access is strictly opt-in, filters only selected banking apps and official bank accounts, and never collects or transmits personal chats or unrelated notifications to developer servers. Shop settings, logos, and payment history stay on your device and can be cleared anytime.
