# SSI-NSO Dashboard 🏥📊

## โครงการผู้ป่วยออร์โธปิดิกส์หลังการผ่าตัดเปลี่ยนข้อสะโพก (Total Hip Arthroplasty: THA)

Dashboard แบบครบวงจรสำหรับการติดตามและวิเคราะห์ข้อมูล Surgical Site Infection (SSI) และ Nurse Sensitive Outcomes (NSO) ในผู้ป่วยที่ได้รับการผ่าตัดเปลี่ยนข้อสะโพก

---

## 🎯 วัตถุประสงค์ของโครงการ

- **ติดตาม SSI Incidence Rate** ในผู้ป่วยที่ได้รับการผ่าตัดเปลี่ยนข้อสะโพก
- **วิเคราะห์ปัจจัยเสี่ยง** และ compliance ของการดูแลก่อน ระหว่าง และหลังการผ่าตัด
- **ประเมิน Nurse Sensitive Outcomes** เพื่อปรับปรุงคุณภาพการพยาบาล
- **สร้าง Benchmarking** เพื่อการปรับปรุงอย่างต่อเนื่อง

---

## ✨ ฟีเจอร์หลักที่พัฒนาเสร็จแล้ว

### 🔹 1. Patient Baseline Overview
- **จำนวนผู้ป่วยทั้งหมด**: 50 คน
- **การแจกแจงตามอายุและเพศ**: แสดงในรูปแบบ Bar Chart
- **ค่าเฉลี่ย**: อายุ, BMI, เปอร์เซ็นต์เพศหญิง
- **Pre-operative Risk Factors**: DM, HT, CKD, COPD, Anemia, Immunocompromised, Smoking

### 🔹 2. Pre-operative Care Compliance
- **CHG Bath Advice**: เปอร์เซ็นต์ผู้ป่วยที่ได้รับคำแนะนำ
- **CHG Bath Done**: เปอร์เซ็นต์ผู้ป่วยที่ทำจริง
- **Antibiotic Prophylaxis**: การได้รับยาป้องกันการติดเชื้อ
- **P/I Complete**: Patient Instruction ครบถ้วน (wound care, nutrition, medication stop, red flag)

### 🔹 3. Intra-operative Risk Indicators
- **ระยะเวลาผ่าตัดเฉลี่ย**: นาที
- **Blood Loss > 500mL**: เปอร์เซ็นต์ผู้ป่วยที่เสียเลือดมาก
- **Hypothermia < 36°C**: เปอร์เซ็นต์ผู้ป่วยที่มีอุณหภูมิต่ำ
- **Hyperglycemia > 180mg/dL**: เปอร์เซ็นต์ผู้ป่วยที่มีน้ำตาลสูง

### 🔹 4. Post-operative Care Compliance
- **Aseptic Wound Care**: การดูแลแผลแบบ aseptic technique
- **Complete Assessment**: การประเมินแผลครบถ้วน (redness, swelling, discharge, pain)
- **Reinforce Education**: การให้ความรู้เสริมก่อนจำหน่าย
- **Follow-up Call**: การติดตามทางโทรศัพท์ภายใน 72 ชั่วโมง

### 🔹 5. Outcomes (NSO)
- **SSI Incidence Rate**: อัตราการเกิด SSI = 26% (13 เคส จาก 50 คน)
- **SSI Classification**: การแยกประเภท SSI - ทั้งหมด 13 เคส เป็น Superficial SSI (100%)
- **SSI Onset Interval**: ระยะเวลาการเกิด SSI หลังผ่าตัด
- **Length of Stay Distribution**: เปรียบเทียบระยะเวลาพักรักษาระหว่างกลุ่มที่มีและไม่มี SSI
- **Patient Satisfaction**: คะแนนความพึงพอใจเฉลี่ย (Instruction และ Wound Care)
- **SSI vs Laboratory Values**: ความสัมพันธ์ระหว่าง SSI กับค่า lab (HCT, Albumin)
- **Pre-operative Wound Status vs SSI Risk**: ความสัมพันธ์ระหว่าง wound classification กับ SSI rate
- **SSI vs ASA Classification**: อัตรา SSI ในแต่ละระดับ ASA
- **Pre-operative Wound vs SSI**: ความสัมพันธ์ระหว่าง wound classification กับอัตรา SSI

### 🔹 6. Benchmarking & Drill-down Analysis
- **Compliance vs SSI Outcome**: Scatter Plot แสดงความสัมพันธ์
- **Risk Factor Analysis**: เปรียบเทียบ SSI Rate ระหว่างกลุ่มที่มี/ไม่มี risk factors

### 🔹 7. Patient Data Table (ใหม่!)
- **ตารางข้อมูลผู้ป่วยแบบครบถ้วน**: แสดงข้อมูลทั้ง 50 รายแบบ interactive table
- **ระบบค้นหาและกรองข้อมูล**: ค้นหาจาก Patient ID, กรองตามอายุ, เพศ, SSI status
- **การเรียงลำดับข้อมูล**: คลิกที่ header เพื่อ sort ตาม column ต่างๆ
- **Pagination**: แสดงข้อมูลแบบหน้า พร้อมเลือกจำนวนแถวต่อหน้า (10, 25, 50, 100)
- **สถิติแบบ Real-time**: แสดงจำนวนผู้ป่วยที่กรอง, SSI cases, อายุเฉลี่ย, BMI เฉลี่ย
- **Export CSV**: ส่งออกข้อมูลที่กรองแล้วเป็นไฟล์ CSV

### 🔹 8. Enhanced Features (ใหม่!)
- **🎛️ Advanced Filters**: กรองข้อมูลขั้นสูง 6 เกณฑ์ (เพศ, อายุ, ASA, DM, Smoking, SSI)
- **📊 Enhanced KPI Cards**: 6 การ์ดสถิติหลักพร้อม animations และ real-time updates
- **📈 Patient Baseline Charts**: 4 กราฟเพิ่มเติม (Age Histogram, ASA Classification, Comorbidities, Smoking Status)
- **🔄 Real-time Sync**: การกรองข้อมูลส่งผลกับ KPIs, กราฟ, และตารางทันที
- **🎨 Enhanced UI/UX**: animations, hover effects, และ responsive design ที่ดีขึ้น

### 🔹 9. SSI Root Cause Analysis (ใหม่!)
- **🎯 Risk Factor Analysis**: วิเคราะห์ปัจจัยเสี่ยงที่ส่งผลต่อ SSI 26%
- **⚠️ Process Compliance Failures**: ระบุจุดบกพร่องในกระบวนการดูแล
- **🏥 Intra-operative Risk Analysis**: วิเคราะห์ความเสี่ยงระหว่างผ่าตัด
- **📊 Multivariate Risk Score**: คะแนนความเสี่ยงแบบหลายตัวแปร
- **🔄 Process Failure Analysis**: วิเคราะห์ความล้มเหลวของกระบวนการ
- **💡 Key Findings & Recommendations**: สรุปผลการวิเคราะห์และข้อเสนอแนะ

---

## 🚀 ฟีเจอร์ Interactive ที่มีอยู่

### 📊 การแสดงผลแบบ Real-time
- **กราฟและแผนภูมิ**: ใช้ Chart.js สำหรับการแสดงผลแบบ Interactive
- **Progress Bars**: แสดง compliance rate แบบ animated
- **Status Indicators**: สัญญาณไฟบอกสถานะ (เขียว/เหลือง/แดง)

### 🎮 การควบคุมและนำทาง
- **Tab Navigation**: สลับระหว่าง Dashboard Overview และ Patient Data
- **รีเฟรชข้อมูล**: ปุ่ม Refresh (Ctrl+R)
- **ส่งออกข้อมูล**: Export เป็น JSON (Ctrl+S) และ CSV สำหรับ Patient Data
- **พิมพ์ Dashboard**: Print-friendly format (Ctrl+P)
- **ค้นหาและกรองข้อมูล**: ระบบค้นหาขั้นสูงใน Patient Data Tab
- **Responsive Design**: รองรับ Mobile, Tablet, Desktop

### 🎨 Visual Enhancements
- **Animations**: การเคลื่อนไหวเมื่อโหลดข้อมูล
- **Hover Effects**: เอฟเฟ็กต์เมื่อ mouse hover
- **Color-coded Indicators**: สีแสดงสถานะต่างๆ
- **Dark Mode Support**: รองรับ Dark Mode

---

## 🛠️ เทคโนโลยีที่ใช้

### Frontend Libraries
- **Chart.js**: สำหรับการสร้างกราฟและแผนภูมิ
- **Tailwind CSS**: Framework CSS สำหรับ styling
- **Font Awesome**: ไอคอนต่างๆ
- **Google Fonts (Inter)**: ฟอนต์หลัก

### JavaScript Modules
- **DataProcessor**: ประมวลผลข้อมูล CSV และคำนวณสถิติ
- **ChartManager**: จัดการกราฟและแผนภูมิทั้งหมด
- **PatientDataManager**: จัดการตารางข้อมูลผู้ป่วย, การค้นหา, กรอง, และ export
- **SSIDashboard**: Controller หลักของ Dashboard

---

## 📁 โครงสร้างไฟล์

```
📦 SSI-NSO-Dashboard/
├── 📜 index.html                 # หน้าหลัก Dashboard
├── 📁 css/
│   └── 📜 dashboard-styles.css   # Styles เพิ่มเติม
├── 📁 js/
│   ├── 📜 data-processor.js      # ประมวลผลข้อมูล
│   ├── 📜 charts.js              # จัดการกราฟ
│   ├── 📜 patient-data.js        # จัดการตารางข้อมูลผู้ป่วย
│   └── 📜 dashboard.js           # Controller หลัก
├── 📁 data/
│   └── 📜 patient_surgical_data.csv # ข้อมูลผู้ป่วย (50 cases)
└── 📜 README.md                  # เอกสารนี้
```

---

## 🎯 การใช้งาน Dashboard

### เปิดใช้งาน
1. เปิดไฟล์ `index.html` ในเว็บเบราว์เซอร์
2. Dashboard จะโหลดข้อมูลจากไฟล์ CSV อัตโนมัติ
3. กราฟและสถิติจะแสดงผลภายใน 3-5 วินาที

### การนำทางและการใช้งาน
- **Dashboard Overview Tab**: แสดงข้อมูลสรุปและกราฟทั้งหมด
- **Patient Data Tab**: ตารางข้อมูลผู้ป่วยแบบ interactive พร้อมระบบค้นหา
- **แต่ละ Section**: สามารถ scroll ลงมาดูรายละเอียดแต่ละส่วน
- **Interactive Charts**: คลิกที่กราฟเพื่อดูรายละเอียดเพิ่มเติม
- **Table Features**: เรียงลำดับ, ค้นหา, กรองข้อมูล, export CSV

### Keyboard Shortcuts
- **Ctrl + R**: รีเฟรชข้อมูล
- **Ctrl + S**: ส่งออกข้อมูล
- **Ctrl + P**: พิมพ์ Dashboard

---

## 📈 ข้อมูลที่แสดงผล

### ข้อมูลทั้งหมด: 50 ผู้ป่วย
- **ข้อมูลพื้นฐาน**: อายุ, เพศ, น้ำหนัก, ส่วนสูง, BMI
- **Risk Factors**: DM, HT, CKD, COPD, Anemia, etc.
- **Pre-op Care**: CHG bath, antibiotic prophylaxis, P/I
- **Intra-op Data**: ระยะเวลาผ่าตัด, blood loss, temperature, glucose
- **Post-op Care**: wound care, assessment, education, follow-up
- **Outcomes**: SSI outcome, satisfaction scores

---

## 🔧 การปรับแต่งและพัฒนาต่อ

### ฟีเจอร์ที่สามารถเพิ่มได้
1. **Advanced Data Filtering**: กรองข้อมูลตามเกณฑ์ที่ซับซ้อนขึ้น
2. **Time Range Selection**: เลือกช่วงเวลาที่ต้องการดู
3. **Comparison Mode**: เปรียบเทียบข้อมูลระหว่างช่วงเวลา
4. **Advanced Analytics**: การวิเคราะห์เชิงลึกเพิ่มเติม
5. **Alert System**: แจ้งเตือนเมื่อมีค่าผิดปกติ
6. **Individual Patient Dashboard**: หน้ารายละเอียดผู้ป่วยแต่ละราย
7. **Data Visualization in Patient Table**: กราฟเล็กๆ ในตาราง

### การเชื่อมต่อข้อมูลเพิ่มเติม
- **Real-time Data**: เชื่อมต่อกับระบบ EMR
- **API Integration**: รับข้อมูลจาก External APIs
- **Database**: เชื่อมต่อกับ Database หลัก

---

## 🎨 Responsive Design

Dashboard รองรับการแสดงผลในหลายขนาดหน้าจอ:

### 📱 Mobile (< 640px)
- Layout แบบ single column
- กราฏขนาดเล็ก
- Navigation แบบ touch-friendly

### 📊 Tablet (640px - 1024px)
- Layout แบบ 2 columns
- กราฟขนาดกลาง
- Touch และ mouse navigation

### 💻 Desktop (> 1024px)
- Layout แบบ full grid
- กราฟขนาดใหญ่
- Mouse interaction ครบครัน

---

## 🔒 การรักษาความปลอดภัย

- **Static Website**: ไม่มี server-side processing
- **Local Data**: ข้อมูลถูกประมวลผล client-side
- **No Personal Data**: ข้อมูลถูก anonymized แล้ว
- **HTTPS Ready**: สามารถใช้งานผ่าน HTTPS ได้

---

## 📞 การสนับสนุนและติดต่อ

สำหรับคำถาม การปรับแต่ง หรือการพัฒนาเพิ่มเติม:

- **Email**: รองรับการติดต่อผ่านระบบ
- **Documentation**: เอกสารครบครันในโค้ด
- **Maintenance**: พร้อมสำหรับการบำรุงรักษา

---

## 🏆 สรุป

Dashboard นี้ให้ภาพรวมครบถ้วนของโครงการ SSI-NSO สำหรับผู้ป่วยออร์โธปิดิกส์ ด้วย:

✅ **ข้อมูลครบครัน** - ครอบคลุมทุก phase ของการดูแล  
✅ **การแสดงผลสวยงาม** - กราฟและแผนภูมิ interactive  
✅ **ตารางข้อมูลผู้ป่วยแบบครบถ้วน** - พร้อมระบบค้นหาและกรอง  
✅ **ใช้งานง่าย** - Interface ที่เป็นมิตรกับผู้ใช้  
✅ **Responsive Design** - รองรับทุกอุปกรณ์  
✅ **Performance ดี** - โหลดเร็ว ใช้งานลื่น  
✅ **Export ข้อมูล** - ส่งออกเป็น JSON และ CSV  

---

## 🆕 ฟีเจอร์ใหม่ที่เพิ่มเติม - Patient Data Tab

### 📋 **ตารางข้อมูลผู้ป่วยแบบ Interactive**
- **25+ Columns**: แสดงข้อมูลครบถ้วนทุกฟิลด์จากไฟล์ CSV
- **Smart Search**: ค้นหาจาก Patient ID แบบ real-time
- **Advanced Filtering**: กรองตามอายุ, เพศ, SSI status
- **Sortable Columns**: คลิกที่ header เพื่อเรียงลำดับ
- **Pagination**: แบ่งหน้าพร้อมเลือกจำนวนแถวต่อหน้า

### 📊 **สถิติแบบ Dynamic**
- **Real-time Stats**: อัปเดตสถิติตามข้อมูลที่กรอง
- **Color-coded Indicators**: สี่แสดงสถานะต่างๆ (SSI, Gender, Yes/No)
- **Satisfaction Scores**: แสดงคะแนนความพึงพอใจแบบมีสี

### 💾 **Export & Print**
- **CSV Export**: ส่งออกข้อมูลที่กรองแล้ว
- **Print-friendly**: พิมพ์ตารางได้อย่างสวยงาม
- **Thai Language Support**: รองรับการแสดงผลภาษาไทยครบถ้วน

พร้อมสำหรับการนำไปใช้งานจริงในการติดตามและปรับปรุงคุณภาพการพยาบาลแล้ว! 🚀