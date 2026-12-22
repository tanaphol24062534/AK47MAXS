# คู่มือการแปลงโปรเจกต์ "AK47MAXS" เป็นไฟล์ APK จริง

- **URL ปลายทาง:** https://maxs789.com/
- **ชื่อแอพ:** AK47MAXS
- **Package ID:** `com.maxs789`
- **เวอร์ชัน:** 1.0.0 (build 1)

---

## วิธีที่ 1: สร้างไฟล์ APK ฟรีผ่าน GitHub Actions (แนะนำ — ไม่ต้องติดตั้งโปรแกรม)

1. สร้าง Repository ใหม่บน [GitHub](https://github.com/new) (ตั้งชื่ออะไรก็ได้)
2. แตกไฟล์ ZIP นี้ แล้วอัปโหลดไฟล์ทั้งหมดขึ้น Repository (อย่าลืมโฟลเดอร์ `.github/workflows/build-apk.yml`)
3. ไปที่แท็บ **Actions** บน Repository แล้วรอประมาณ 2–3 นาที
4. กดเข้าไปที่งาน **Build Android APK** ที่ขึ้นเครื่องหมายถูกสีเขียว
5. ดาวน์โหลดไฟล์ **ak47maxs-apk** จะได้ไฟล์ `app-debug.apk` พร้อมติดตั้งลงมือถือ Android ได้ทันที!

---

## วิธีที่ 2: เปิดใน Android Studio (สำหรับคอมพิวเตอร์)

1. เปิดโปรแกรม Android Studio แล้วเลือก **Open** ไปยังโฟลเดอร์ที่แตกไฟล์ไว้
2. รอ Gradle Sync เสร็จสิ้น
3. ไปที่เมนู **Build > Build Bundle(s) / APK(s) > Build APK(s)**
4. นำไฟล์ `app/build/outputs/apk/debug/app-debug.apk` ไปติดตั้งบนมือถือ Android
