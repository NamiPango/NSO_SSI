# คู่มือการอ่านและแปลความหมายกราฟ SSI-NSO Dashboard
## ทุกกราฟ พร้อมวิธีการอ่าน อธิบาย และแปลความหมาย

### **🔄 การอัพเดทล่าสุด:**
- **ลบกราฟ SSI Trend รายเดือน** - เนื่องจากมีปัญหาข้อมูลที่ไม่ถูกต้อง
- **แก้ไขกราฟ SSI Classification** - แสดง Superficial SSI ทั้งหมด 13 เคส (100%)
- **กราฟทั้งหมด:** 28 กราฟ (ลดจากเดิม 29 กราฟ)

---

## 📊 **Section 1: Patient Baseline Overview Charts**

### **Chart 1: การแจกแจงตามอายุและเพศ (Age and Gender Distribution)**

**ประเภทกราฟ:** Bar Chart แบบ Grouped
**แกน X:** กลุ่มอายุ (50-59, 60-69, 70-79, 80+ ปี)
**แกน Y:** จำนวนผู้ป่วย (คน)

#### **วิธีการอ่าน:**
1. **ดูความสูงของแท่งแต่ละกลุ่มอายุ** - แท่งสูงกว่า = ผู้ป่วยมากกว่า
2. **เปรียบเทียบระหว่างเพศ** - แท่งสีน้ำเงิน (ชาย) vs สีชมพู (หญิง)
3. **หา Peak age group** - กลุ่มอายุที่มีผู้ป่วยมากที่สุด

#### **การแปลความหมาย:**
- **70-79 ปี สูงที่สุด (32%)** → "ผู้ป่วยส่วนใหญ่เป็นผู้สูงอายุ เสี่ยงต่อ complications สูง"
- **เพศหญิงมากกว่าชาย (60:40)** → "อาจมี gender-specific risk factors"
- **อายุ >70 ปี = 68%** → "กลุ่มเสี่ยงสูงเด่นชัด ต้องเตรียม intensive care"

#### **Clinical Significance:**
- **อายุ >70 ปี:** เพิ่ม SSI risk 1.5-2 เท่า
- **เพศหญิง:** มี comorbidities มากกว่า (osteoporosis, hormonal factors)
- **การแปลผล:** "Population นี้เป็น high-risk group ต้อง enhanced protocols"

---

### **Chart 2: ASA Classification Distribution**

**ประเภทกราฟ:** Pie Chart หรือ Donut Chart
**ข้อมูล:** ASA I, II, III, IV (ระดับความเสี่ยงในการผ่าตัด)

#### **วิธีการอ่าน:**
1. **ดูขนาดของแต่ละชิ้น (slice)** - ยิ่งใหญ่ = สัดส่วนมากกว่า
2. **เปอร์เซ็นต์แต่ละ ASA class** - hover เพื่อดูตัวเลขแท้จริง
3. **สีและ legend** - แต่ละสี = ระดับ ASA ที่ต่างกัน

#### **การแปลความหมาย:**
- **ASA I (สีเขียว): 8%** → "ผู้ป่วยปกติ - ความเสี่ยงต่ำ"
- **ASA II (สีเหลือง): 44%** → "มี comorbidity เล็กน้อย - ความเสี่ยงปานกลาง"
- **ASA III (สีส้ม): 48%** → "⚠️ กลุ่มเสี่ยงสูง - มี severe systemic disease"
- **ASA IV (สีแดง): 0%** → "ไม่มีผู้ป่วย life-threatening condition"

#### **การแปลผลเชิงคลินิก:**
- **ASA III = 48%** → "เกือบครึ่งหนึ่งเป็นผู้ป่วยเสี่ยงสูง"
- **Combined ASA III+IV = 48%** → "ต้องมี specialized anesthesia care"
- **Action Required:** "Enhanced pre-op optimization สำหรับ ASA III"

---

### **Chart 3: Laboratory Values Distribution**

**ประเภทกราฟ:** Box Plot หรือ Multiple Bar Chart
**ข้อมูล:** Hematocrit, Albumin levels

#### **วิธีการอ่าน:**
1. **Hematocrit (HCT)**
   - **ค่าปกติ:** ชาย >39%, หญิง >36%
   - **ดูแท่งกราฟ:** สีเขียว = ปกติ, สีแดง = ต่ำ
2. **Albumin**
   - **ค่าปกติ:** >3.5 g/dL
   - **ดูการกระจาย:** จำนวนผู้ป่วยในแต่ละช่วง

#### **การแปลความหมาย:**
- **HCT <36%: 28% ของผู้ป่วย** → "มีภาวะโลหิตจาง (Anemia) อย่างมีนัยสำคัญ"
- **Albumin <3.5: 22% ของผู้ป่วย** → "มี Malnutrition/Hypoproteinemia"
- **HCT เฉลี่ย: 38.4%** → "อยู่ในเกณฑ์เสี่ยง borderline"

#### **Clinical Impact:**
- **Anemia** → ลด tissue oxygenation → เพิ่ม SSI risk
- **Hypoalbuminemia** → ลด wound healing → เพิ่ม infection risk
- **Combined effect** → ถ้ามีทั้งคู่ = เพิ่ม risk 2-3 เท่า

---

### **Chart 4: Smoking Behavior**

**ประเภทกราฟ:** Stacked Bar Chart หรือ Pie Chart
**ข้อมูล:** Never, Former, Current smoker

#### **วิธีการอ่าน:**
1. **Never Smoker (สีเขียว)** - ไม่เคยสูบบุหรี่
2. **Former Smoker (สีเหลือง)** - เลิกสูบแล้ว
3. **Current Smoker (สีแดง)** - ยังสูบอยู่
4. **ดูสัดส่วนแต่ละกลุ่ม** และเปรียบเทียบ

#### **การแปลความหมาย:**
- **Never: 52%** → "กลุ่มความเสี่ยงต่ำ"
- **Former: 30%** → "เคยสูบ แต่ risk ลดลงแล้ว"
- **Current: 18%** → "⚠️ กลุ่มเสี่ยงสูง - ต้องการ intervention"

#### **Clinical Significance:**
- **Current smoker:** เพิ่ม SSI risk 2-4 เท่า
- **Mechanism:** ลด tissue perfusion, ลด immune function
- **Action:** "Smoking cessation ก่อนผ่าตัดอย่างน้อย 4 สัปดาห์"

---

### **Chart 5: Pre-operative Risk Factors Overview**

**ประเภทกราฟ:** Horizontal Bar Chart
**ข้อมูล:** DM, HT, CKD, COPD, Anemia, Immunocompromised, Malnutrition

#### **วิธีการอ่าน:**
1. **แกน Y:** ประเภท comorbidity
2. **แกน X:** เปอร์เซ็นต์ผู้ป่วยที่มี condition นั้น
3. **ความยาวของแท่ง** = ความชุกของ risk factor
4. **สีของแท่ง:** แดง = high risk, เหลือง = medium, เขียว = low

#### **การแปลความหมาย:**
- **Diabetes (40%)** → "ปัจจัยเสี่ยงสูงสุด - ส่งผลต่อ wound healing"
- **Hypertension (64%)** → "มากที่สุด แต่ controlable risk"
- **Anemia (28%)** → "นัยสำคัญ - ต้องการ correction"
- **CKD (12%)** → "น้อย แต่รุนแรงเมื่อมี"

#### **Risk Stratification:**
- **0-1 factors: Low risk**
- **2-3 factors: Medium risk**
- **4+ factors: High risk** - ต้อง intensive monitoring

---

## ⚕️ **Section 2: Pre-operative Care Compliance Charts**

### **Chart 6: Pre-operative Care Compliance Overview**

**ประเภทกราฟ:** Multiple Bar Chart
**ข้อมูล:** CHG Bath Advice, CHG Bath Done, Antibiotic Prophylaxis, P/I Complete

#### **วิธีการอ่าน:**
1. **แกน X:** ประเภท intervention
2. **แกน Y:** เปอร์เซ็นต์ compliance
3. **เส้นเป้าหมาย (Target line):** 90% - มาตรฐานที่ต้องการ
4. **สีแท่ง:** เขียว = ≥90%, เหลือง = 70-89%, แดง = <70%

#### **การแปลความหมาย:**
- **CHG Bath Advice: 84%** → "ให้คำแนะนำได้ดี แต่ยังไม่ถึงเป้าหมาย"
- **CHG Bath Done: 76%** → "⚠️ Gap ระหว่างการแนะนำกับการทำจริง"
- **Antibiotic Prophylaxis: 88%** → "ใกล้เป้าหมาย แต่ยังปรับปรุงได้"
- **P/I Complete: 92%** → "✅ บรรลุเป้าหมาย"

#### **Action Items:**
- **CHG Bath compliance ต่ำ** → เพิ่ม patient education
- **Antibiotic timing** → ปรับปรุง workflow OR
- **Target:** ทุก item ≥95%

---

### **Chart 7: Hair Removal Methods**

**ประเภทกราฟ:** Pie Chart
**ข้อมูล:** Electric Clipper, Razor, Depilatory, No removal

#### **วิธีการอ่าน:**
1. **ขนาดของแต่ละชิ้น** = สัดส่วนการใช้แต่ละวิธี
2. **สี:** เขียว = recommended method, แดง = high risk method
3. **เปอร์เซ็นต์** ที่แสดงใน tooltip

#### **การแปลความหมาย:**
- **Electric Clipper: 74%** → "✅ วิธีที่แนะนำ แต่ยังไม่ 100%"
- **Razor: 18%** → "⚠️ วิธีที่เพิ่มความเสี่ยง"
- **Depilatory: 6%** → "วิธีทางเลือก แต่มี risk"
- **No removal: 2%** → "ไม่จำเป็นในบางกรณี"

#### **Clinical Recommendations:**
- **Target: 100% Electric clipper**
- **Avoid: Razor** (เพิ่ม micro-cuts)
- **Action:** Training และ policy enforcement

---

### **Chart 8: Pre-operative Wound Presence**

**ประเภทกราฟ:** Simple Bar Chart หรือ Pie Chart
**ข้อมูล:** Clean, Clean-Contaminated, Contaminated

#### **วิธีการอ่าน:**
1. **Clean (เขียว):** ไม่มีการติดเชื้อ - ความเสี่ยง SSI <2%
2. **Clean-Contaminated (เหลือง):** มีการเข้าถึง GI/GU tract - risk 3-11%
3. **Contaminated (แดง):** มีการปนเปื้อน - risk >20%

#### **การแปลความหมาย:**
- **Clean: 96%** → "✅ ส่วนใหญ่เป็น elective surgery"
- **Clean-Contaminated: 4%** → "มีบางกรณีที่ซับซ้อน"
- **Contaminated: 0%** → "ไม่มีกรณี emergency หรือ infected"

#### **Expected vs Actual:**
- **Hip replacement ควรเป็น Clean 100%**
- **4% Clean-contaminated** → ต้องสืบหาสาเหตุ
- **Possible causes:** Concurrent procedures, complications

---

### **Chart 9: Fasting Glucose Distribution**

**ประเภทกราฟ:** Histogram หรือ Box Plot
**ข้อมูล:** ระดับน้ำตาลในเลือดขณะอดอาหาร

#### **วิธีการอ่าน:**
1. **แกน X:** ระดับ glucose (mg/dL)
2. **แกน Y:** จำนวนผู้ป่วย
3. **เส้น reference:** 
   - <100 mg/dL = Normal
   - 100-125 = Pre-diabetes
   - ≥126 = Diabetes

#### **การแปลความหมาย:**
- **<100 mg/dL: 42%** → "ปกติ - ความเสี่ยงต่ำ"
- **100-125 mg/dL: 28%** → "Pre-diabetes - ความเสี่ยงกลาง"
- **≥126 mg/dL: 30%** → "⚠️ DM ไม่ควบคุม - ความเสี่ยงสูง"

#### **Clinical Action:**
- **Target: >80% ควร <120 mg/dL**
- **30% มี poor glucose control** → ปรับยา pre-op
- **Consider:** เลื่อน surgery ถ้า >200 mg/dL

---

## 🔬 **Section 3: Intra-operative Risk Indicators Charts**

### **Chart 10: การแจกแจงระยะเวลาผ่าตัด (Surgery Duration Distribution)**

**ประเภทกราฟ:** Histogram
**ข้อมูล:** ระยะเวลาผ่าตัดเป็นนาที

#### **วิธีการอ่าน:**
1. **แกน X:** ระยะเวลา (นาที) แบ่งเป็นช่วง
2. **แกน Y:** จำนวนผู้ป่วย
3. **เส้น reference:** 180 นาที (3 ชั่วโมง) - threshold สำคัญ
4. **Mean line:** เส้นแสดงค่าเฉลี่ย

#### **การแปลความหมาย:**
- **<120 นาที: 24%** → "การผ่าตัดที่รวดเร็ว - ความเสี่ยงต่ำ"
- **120-180 นาที: 58%** → "ระยะเวลาปกติ - ความเสี่ยงปานกลาง"
- **>180 นาที: 18%** → "⚠️ การผ่าตัดนาน - เพิ่มความเสี่ยง SSI อย่างมาก"
- **ค่าเฉลี่ย: 142 นาที** → "อยู่ในเกณฑ์ที่ยอมรับได้"

#### **Clinical Significance:**
- **>180 นาที** เพิ่ม SSI risk 2.5 เท่า
- **Reasons for prolonged surgery:** Complications, difficult anatomy, surgeon experience
- **Action:** Review cases >3 ชั่วโมง เพื่อหา improvement opportunities

---

### **Chart 11: Blood Loss Distribution**

**ประเภทกราฟ:** Box Plot หรือ Histogram
**ข้อมูล:** ปริมาณเลือดที่เสีย (mL)

#### **วิธีการอ่าน:**
1. **แกน X:** ปริมาณเลือดที่เสีย (mL)
2. **Box plot components:**
   - **Median line:** ค่ากลาง
   - **Box:** Q1-Q3 (50% ของข้อมูล)
   - **Whiskers:** Min-Max range
   - **Outliers:** จุดที่ผิดปกติ

#### **การแปลความหมาย:**
- **Median: 350 mL** → "ปริมาณเลือดเสียปกติ"
- **<500 mL: 76%** → "ส่วนใหญ่อยู่ในเกณฑ์ปกติ"
- **500-1000 mL: 20%** → "เลือดเสียปานกลาง"
- **>1000 mL: 4%** → "⚠️ เลือดเสียมาก - ต้องสืบหาสาเหตุ"

#### **Risk Stratification:**
- **>500 mL** เพิ่ม SSI risk 1.5 เท่า
- **>1000 mL** เพิ่ม risk 3 เท่า + ต้อง transfusion
- **Action:** Review surgical technique, coagulation management

---

### **Chart 12: Antibiotic Timing Distribution**

**ประเภทกราฟ:** Bar Chart
**ข้อมูล:** เวลาให้ยาก่อนผ่าตัด (นาที)

#### **วิธีการอ่าน:**
1. **แกน X:** เวลาก่อนผ่าตัด (นาที)
2. **Target zone:** 30-60 นาทีก่อน incision (สีเขียว)
3. **Early:** >60 นาที (สีเหลือง)
4. **Late:** <30 นาที หรือหลัง incision (สีแดง)

#### **การแปลความหมาย:**
- **30-60 นาที: 78%** → "✅ ตาม guideline แต่ยังปรับปรุงได้"
- **>60 นาที: 14%** → "ให้เร็วเกินไป - อาจ decay ก่อนผ่าตัด"
- **<30 นาที: 8%** → "⚠️ ให้ช้าเกินไป - ไม่มี effective tissue level"

#### **Clinical Standard:**
- **Target: 95% ใน optimal window**
- **Current: 78%** → Gap 17% ต้องปรับปรุง
- **Root causes:** OR scheduling, communication issues

---

### **Chart 13: Intra-operative Glucose Distribution**

**ประเภทกราฟ:** Multiple Line Chart หรือ Area Chart
**ข้อมูล:** ระดับน้ำตาลระหว่างผ่าตัด ตามเวลา

#### **วิธีการอ่าน:**
1. **แกน X:** เวลาระหว่างผ่าตัด (ชั่วโมง)
2. **แกน Y:** ระดับ glucose (mg/dL)
3. **Target zone:** 140-180 mg/dL (สีเขียวอ่อน)
4. **Alert zone:** >200 mg/dL (สีแดง)

#### **การแปลความหมาย:**
- **140-180 mg/dL: 64%** → "การควบคุมดี แต่ยังไม่เพียงพอ"
- **180-200 mg/dL: 22%** → "ระดับเสี่ยง - ต้องการ intervention"
- **>200 mg/dL: 14%** → "⚠️ ไม่ควบคุม - เพิ่มความเสี่ยงอย่างมาก"

#### **Protocol Requirements:**
- **Target: >90% ใน 140-180 mg/dL**
- **Action for >200:** Insulin protocol, frequent monitoring
- **Hyperglycemia เพิ่ม SSI risk 2-3 เท่า**

---

### **Chart 14: Temperature Trend**

**ประเภทกราฟ:** Line Chart with Confidence Intervals
**ข้อมูล:** อุณหภูมิร่างกายระหว่างผ่าตัด

#### **วิธีการอ่าน:**
1. **แกน X:** เวลาระหว่างผ่าตัด
2. **แกน Y:** อุณหภูมิ (°C)
3. **Target zone:** 36.0-37.5°C (สีเขียว)
4. **Hypothermia zone:** <36°C (สีน้ำเงิน)

#### **การแปลความหมาย:**
- **36-37.5°C: 70%** → "การควบคุมอุณหภูมิพอใช้"
- **<36°C: 30%** → "⚠️ Hypothermia อย่างมีนัยสำคัญ"
- **Trend:** มักลดลงในช่วงแรกของการผ่าตัด

#### **Clinical Impact:**
- **Hypothermia เพิ่ม SSI risk 2.1 เท่า**
- **Mechanisms:** ลด immune function, vasoconstriction
- **Action:** Active warming devices, monitor closely

---

### **Chart 15: Operation Duration vs Blood Loss (Correlation)**

**ประเภทกราฟ:** Scatter Plot with Trend Line
**ข้อมูล:** ความสัมพันธ์ระหว่างเวลาและปริมาณเลือดที่เสีย

#### **วิธีการอ่าน:**
1. **แกน X:** ระยะเวลาผ่าตัด (นาที)
2. **แกน Y:** ปริมาณเลือดที่เสีย (mL)
3. **จุดแต่ละจุด:** ผู้ป่วย 1 คน
4. **Trend line:** แสดงความสัมพันธ์
5. **R² value:** ความแข็งแรงของความสัมพันธ์

#### **การแปลความหมาย:**
- **Positive correlation:** เวลานาน → เลือดเสียมาก
- **R² = 0.67** → "ความสัมพันธ์ค่อนข้างแข็งแรง"
- **Outliers:** กรณีที่ไม่ follow pattern (ต้องสืบหา)

#### **Clinical Insights:**
- **ยืนยันความสัมพันธ์** ระหว่าง complexity และ blood loss
- **Target quadrant:** เวลาสั้น + เลือดเสียน้อย
- **Quality improvement:** ลด both parameters พร้อมกัน

---

## 🏥 **Section 4: Post-operative Care Compliance Charts**

### **Chart 16: Post-operative Care Bundle Compliance**

**ประเภทกราฟ:** Radar Chart หรือ Multiple Bar Chart
**ข้อมูล:** Aseptic Wound Care, Complete Assessment, Reinforce Education, Follow-up Call

#### **วิธีการอ่าน:**
1. **Radar chart:** แต่ละแกน = element หนึ่ง
2. **ระยะจากจุดศูนย์กลาง:** ระดับ compliance (0-100%)
3. **เส้นเชื่อม:** สร้าง polygon รูปร่าง
4. **พื้นที่ใน polygon:** Overall performance

#### **การแปลความหมาย:**
- **Aseptic Wound Care: 78%** → "ดี แต่ยังปรับปรุงได้"
- **Complete Assessment: 85%** → "ใกล้เป้าหมาย"
- **Reinforce Education: 72%** → "⚠️ ต่ำสุด - ต้องปรับปรุง"
- **Follow-up Call: 89%** → "✅ ดีที่สุด"

#### **Overall Analysis:**
- **Average compliance: 81%** → ต่ำกว่าเป้าหมาย 90%
- **Weakest point:** Patient education
- **Strongest point:** Follow-up system
- **Action priority:** Improve education protocols

---

## 📈 **Section 5: Outcomes (NSO) Charts**

### **Chart 17: SSI Classification (Updated)**

**ประเภทกราฟ:** Pie Chart แบบ Single Category
**ข้อมูล:** SSI ทั้งหมด 13 เคส เป็น Superficial SSI ทั้งหมด

#### **วิธีการอ่าน:**
1. **ขนาดของวงกลม:** แสดง 100% ของ SSI cases
2. **สีเขียว:** Superficial SSI (การติดเชื้อผิวเผิน)
3. **จำนวน:** 13 เคส (100%)
4. **Tooltip:** แสดงรายละเอียดเมื่อ hover

#### **การแปลความหมาย:**
- **Superficial SSI: 13 เคส (100%)** → "ทั้งหมดเป็นการติดเชื้อผิวเผิน"
- **Deep SSI: 0 เคส** → "ไม่มีการติดเชื้อชั้นลึก"
- **Organ-space SSI: 0 เคส** → "ไม่มีการติดเชื้อในอวัยวะ"

#### **Clinical Significance:**
- **ข้อดี:** Superficial SSI มี prognosis ดีกว่า Deep หรือ Organ-space
- **การรักษา:** ส่วนใหญ่รักษาได้ด้วยยาปฏิชีวนะและการดูแลแผล
- **Morbidity:** ต่ำกว่า SSI ประเภทอื่น แต่ยังส่งผลต่อ LOS และ cost
- **Prevention focus:** ยังคงต้องป้องกันให้ได้ เป้าหมายคือ 0% SSI

#### **Action Items:**
- **แม้เป็น Superficial** ยังต้องหา root causes
- **Bundle compliance** ยังต้องปรับปรุง
- **Patient education** เรื่อง wound care
- **Early detection** เพื่อป้องกันไม่ให้ progression เป็น Deep SSI

---



### **Chart 18: SSI Onset Interval**

**ประเภทกราฟ:** Histogram
**ข้อมูล:** จำนวนวันจากผ่าตัดจนเกิด SSI

#### **วิธีการอ่าน:**
1. **แกน X:** วันที่เกิด SSI (post-op day)
2. **แกน Y:** จำนวนกรณี SSI
3. **Peak:** วันที่มีการเกิด SSI มากที่สุด
4. **Distribution:** รูปแบบการกระจาย

#### **การแปลความหมาย:**
- **Day 3-5: Peak incidence** → "ช่วงวิกฤต"
- **Day 7-14: Secondary peak** → "Late-onset infections"
- **>Day 30: Rare** → "Very late complications"

#### **Surveillance Implications:**
- **Focus monitoring:** Day 3-7 post-op
- **Early detection:** Daily assessment during peak period
- **Discharge planning:** Patient education สำคัญ

---

### **Chart 19: Length of Stay Distribution**

**ประเภทกราฟ:** Comparative Box Plot
**ข้อมูล:** LOS comparison between SSI vs Non-SSI

#### **วิธีการอ่าน:**
1. **Two box plots:** SSI group vs Non-SSI group
2. **Box components:**
   - Median line
   - Q1-Q3 box
   - Whiskers (range)
   - Outliers

#### **การแปลความหมาย:**
- **Non-SSI median: 6.8 วัน** → "ปกติสำหรับ hip replacement"
- **SSI median: 12.4 วัน** → "เพิ่มขึ้น 82%"
- **SSI range:** มี variability สูง (5-25 วัน)

#### **Economic Impact:**
- **Extra 5.6 วัน per SSI case**
- **Cost increase: 2.3x** ต่อราย
- **Hospital capacity:** SSI กระทบ bed turnover

---

### **Chart 20: Patient Satisfaction - Instruction**

**ประเภทกราฟ:** Horizontal Bar Chart
**ข้อมูล:** คะแนนความพึงพอใจในการให้คำแนะนำ (1-5)

#### **วิธีการอ่าน:**
1. **แกน Y:** ระดับคะแนน (1=แย่มาก, 5=ดีมาก)
2. **แกน X:** เปอร์เซ็นต์ผู้ป่วย
3. **สี:** เขียว = ดี (4-5), เหลือง = พอใช้ (3), แดง = แย่ (1-2)

#### **การแปลความหมาย:**
- **Score 5: 65%** → "ส่วนใหญ่พอใจมาก"
- **Score 4: 25%** → "พอใจดี"
- **Score 3: 8%** → "พอใช้"
- **Score 1-2: 2%** → "มีปัญหาเล็กน้อย"

#### **Overall Assessment:**
- **Mean: 4.5/5** → ระดับดีมาก
- **90% ให้ score ≥4** → บรรลุเป้าหมาย
- **Improvement opportunity:** 10% ที่เหลือ

---

### **Chart 21: Patient Satisfaction - Wound Care**

**ประเภทกราฟ:** Similar to Chart 21
**ข้อมูล:** ความพึงพอใจในการดูแลแผล

#### **การแปลความหมาย:**
- **Mean: 4.3/5** → ดี แต่ต่ำกว่าการให้คำแนะนำ
- **Areas for improvement:** Wound assessment technique, pain management during dressing change

---

### **Chart 22: SSI vs Laboratory Values**

**ประเภทกราฟ:** Scatter Plot Matrix
**ข้อมูล:** ความสัมพันธ์ระหว่าง SSI กับ HCT, Albumin

#### **วิธีการอ่าน:**
1. **จุดแดง:** ผู้ป่วยที่มี SSI
2. **จุดเขียว:** ผู้ป่วยที่ไม่มี SSI
3. **แกน X:** HCT level
4. **แกน Y:** Albumin level
5. **Cluster patterns:** การรวมกลุ่มของจุด

#### **การแปลความหมาย:**
- **SSI cases cluster** ในบริเวณ low HCT + low Albumin
- **Non-SSI cases** มี normal values มากกว่า
- **Clear separation:** แสดง predictive value

#### **Clinical Utility:**
- **Risk prediction:** Use lab values เป็น screening tool
- **Pre-op optimization:** Correct anemia และ malnutrition
- **Cut-off values:** HCT <35%, Albumin <3.0

---

### **Chart 23: Pre-operative Wound Status vs SSI Risk**

**ประเภทกราฟ:** Mixed Chart (Bar + Line)
**ข้อมูล:** ความสัมพันธ์ระหว่าง Pre-op wound classification กับ SSI rate

#### **วิธีการอ่าน:**
1. **แกน X:** ประเภท wound classification (Clean, Clean-Contaminated, Contaminated, Dirty)
2. **แกน Y (ซ้าย):** จำนวนผู้ป่วย (คน)
3. **แกน Y (ขวา):** SSI rate (%)
4. **แท่งสีน้ำเงิน:** Total cases ในแต่ละประเภท
5. **แท่งสีแดง:** SSI cases ในแต่ละประเภท
6. **เส้นสีเหลือง:** SSI rate (%) ของแต่ละประเภท

#### **การแปลความหมาย:**
- **Clean wound:** 
  - Total: [จำนวน] cases, SSI: [จำนวน] cases
  - SSI Rate: [%] → "ระดับเสี่ยงต่ำสุด - ตาม literature (<2%)"
- **Clean-Contaminated:**
  - SSI Rate: [%] → "เพิ่มขึ้นปานกลาง (3-11% expected)"
- **Contaminated:**
  - SSI Rate: [%] → "เสี่ยงสูง (15-20% expected)"
- **Dirty:**
  - SSI Rate: [%] → "เสี่ยงสูงสุด (>40% expected)"

#### **Clinical Significance:**
- **Dose-response relationship** ยืนยันว่า wound class เป็น valid predictor
- **Clean operations** ควรมี SSI rate <2% 
- **Higher classifications** ต้องการ enhanced protocols
- **Risk stratification** สำหรับ resource allocation

#### **Quality Indicators:**
- **Clean cases = [%]** ของ total → ควรเป็น >90% ใน elective surgery
- **Unexpected classifications** → สืบหาสาเหตุ (emergency cases, complications)
- **SSI prevention strategies** ต้องปรับตาม wound class

---



### **Chart 24: Pre-operative Wound Status vs SSI Risk**

**ประเภทกราฟ:** Mixed Chart (Bar + Line)
**ข้อมูล:** ความสัมพันธ์ระหว่าง wound classification และ SSI rate

#### **วิธีการอ่าน:**
1. **แกน X:** Wound classifications (Clean, Clean-Contaminated, Contaminated, Dirty)
2. **แกน Y ซ้าย:** จำนวนผู้ป่วย (แท่งกราฟ)
3. **แกน Y ขวา:** SSI Rate % (เส้นกราฟ)
4. **แท่งน้ำเงิน:** Total cases
5. **แท่งแดง:** SSI cases  
6. **เส้นเหลือง:** SSI rate %

#### **การแปลความหมาย (ตัวอย่าง):**
- **Clean: 48 cases, 12 SSI (25%)** → "แม้เป็น clean แต่ยังมี SSI สูง"
- **Clean-Contaminated: 2 cases, 1 SSI (50%)** → "เพิ่มความเสี่ยงอย่างชัดเจน"
- **Contaminated/Dirty: 0 cases** → "ไม่มีในกลุ่มศึกษานี้"

#### **Clinical Significance:**
- **ยืนยัน CDC wound classification** เป็น predictor ที่ดี
- **แม้ clean cases** ยังมี SSI 25% - ต้องหาปัจจัยอื่น
- **Progressive risk:** Clean < Clean-Contaminated < Contaminated < Dirty

#### **Expected SSI Rates (Literature):**
- **Clean: 1-5%** (ข้อมูลเรา 25% = สูงมาก)
- **Clean-Contaminated: 3-11%** (ข้อมูลเรา 50% = สูงมาก)  
- **Contaminated: 10-17%**
- **Dirty: >27%**

#### **Action Items:**
1. **สำหรับ Clean cases:** หา modifiable risk factors อื่น
2. **Bundle compliance:** เพิ่มความเข้มงวดสำหรับทุกประเภท
3. **Risk stratification:** ใช้ wound class ร่วมกับปัจจัยอื่น
4. **Quality improvement:** เป้าหมายลด SSI rate ให้ใกล้ literature

#### **การแปลผลเพิ่มเติม:**
- **ถ้า Clean cases มี SSI สูง** → ปัญหาอยู่ที่ process หรือ patient factors
- **Dose-response relationship** → ยืนยันความถูกต้องของ classification system  
- **Focus intervention** → Clean cases เพราะมีจำนวนมากที่สุด

---

## 🎯 **Section 6: SSI Root Cause Analysis Charts**

### **Chart 25: Risk Factor Analysis (Relative Risk)**

**ประเภทกราฟ:** Forest Plot หรือ Horizontal Bar Chart
**ข้อมูล:** Relative Risk ของแต่ละ risk factor

#### **วิธีการอ่าน:**
1. **แกน Y:** Risk factors
2. **แกน X:** Relative Risk (RR) scale (log scale)
3. **จุด + เส้น:** Point estimate + Confidence interval
4. **เส้นแนวตั้ง:** RR = 1.0 (no effect)
5. **ค่าขวาของเส้น:** เพิ่ม risk, ซ้าย = ลด risk

#### **การแปลความหมาย:**
- **Obesity (BMI ≥30): RR = 3.2** → "เพิ่มความเสี่ยง 220%"
- **Diabetes: RR = 2.8** → "เพิ่มความเสี่ยง 180%"
- **Surgery >180min: RR = 2.5** → "เพิ่มความเสี่ยง 150%"
- **Hypothermia: RR = 2.1** → "เพิ่มความเสี่ยง 110%"

#### **Priority Ranking:**
1. **Obesity** - ต้องการ weight management
2. **Diabetes** - glucose control เข้มงวด  
3. **Long surgery** - ปรับปรุง surgical technique
4. **Temperature** - active warming protocol

---

### **Chart 26: Process Compliance Failures**

**ประเภทกราฟ:** Waterfall Chart หรือ Stacked Bar
**ข้อมูล:** % ของ SSI cases ที่เกิดจาก process failure

#### **วิธีการอ่าน:**
1. **แต่ละแท่ง:** Process element
2. **ความสูง:** % of SSI cases ที่มี failure นั้น
3. **สี:** แดงเข้ม = high impact, เหลือง = medium

#### **การแปลความหมาย:**
- **Pre-op bundle failure: 54%** → "มากกว่าครึ่งมี gap"
- **Intra-op bundle failure: 38%** → "ปัญหาระหว่างผ่าตัด"
- **Post-op bundle failure: 29%** → "การดูแลหลังผ่าตัด"

#### **Action Priority:**
1. **Pre-op optimization** - highest impact
2. **OR protocol adherence** 
3. **Post-op monitoring enhancement**

---

### **Chart 27: Intra-operative Risk Analysis**

**ประเภทกราฟ:** Heat Map หรือ Matrix Chart
**ข้อมูล:** Combination effects ของ intra-op factors

#### **วิธีการอ่าน:**
1. **แกน X:** Factor 1 (e.g., Surgery duration)
2. **แกน Y:** Factor 2 (e.g., Blood loss)
3. **สี:** อัตรา SSI (เขียว = ต่ำ, แดง = สูง)
4. **ช่องแต่ละช่อง:** Combination scenario

#### **การแปลความหมาย:**
- **Short + Low loss:** 5% SSI (เขียว)
- **Long + High loss:** 67% SSI (แดงเข้ม)
- **Mixed scenarios:** ความเสี่ยงระดับกลาง

#### **Synergistic Effects:**
- **Multiple risk factors** มี multiplicative effect
- **Target:** Minimize all risk factors พร้อมกัน
- **Priority interventions:** Address highest risk combinations

---

### **Chart 28: Multivariate Risk Score**

**ประเภทกราฟ:** Mixed Chart (Bar + Line)
**ข้อมูล:** SSI rate ตาม multivariate risk score (0-16 คะแนน)

#### **วิธีการอ่าน:**
1. **แกน X:** Risk score (0-6+ คะแนน)
2. **แกน Y ซ้าย:** SSI rate (%)
3. **แกน Y ขวา:** จำนวนผู้ป่วย
4. **แท่งสีน้ำเงิน:** จำนวนผู้ป่วยในแต่ละ score
5. **เส้นสีแดง:** SSI rate ของแต่ละ score group

#### **การคำนวณ Risk Score (0-16 คะแนน):**

##### **Demographics (0-3 คะแนน):**
- อายุ >65 ปี = +1
- เพศหญิง = +1  
- BMI >30 = +1

##### **Comorbidities (0-5 คะแนน):**
- Diabetes = +1
- Hypertension = +1
- CKD = +1
- COPD = +1
- Anemia = +1

##### **Process Failures (0-5 คะแนน):**
- CHG bath ไม่ทำ = +1
- Antibiotic prophylaxis ไม่ได้ = +1
- PI wound care ไม่ได้ = +1
- Aseptic wound care ไม่ได้ = +1
- Telephone follow-up ไม่ได้ = +1

##### **Intra-operative Risks (0-3 คะแนน):**
- ผ่าตัด >120 นาที = +1
- เลือดเสีย >500 mL = +1
- Intra-op glucose >180 mg/dL = +1

#### **การแปลความหมาย:**
- **Score 0-2: Low Risk** → SSI rate ~8-15%
- **Score 3-5: Medium Risk** → SSI rate ~25-40%  
- **Score 6+: High Risk** → SSI rate >60%

#### **Clinical Application:**
- **Pre-operative risk assessment** และ patient counseling
- **Resource allocation** - high-risk patients ต้องการ intensive monitoring
- **Prevention strategy selection** - customize ตาม risk level
- **Quality improvement** - focus ที่ modifiable factors (process failures)
- **Benchmarking** - compare risk-adjusted outcomes

---

### **Chart 29: Process Failure Analysis**

**ประเภทกราฟ:** Pareto Chart
**ข้อมูล:** Frequency และ cumulative % ของ process failures

#### **วิธีการอ่าน:**
1. **แท่ง (ซ้าย):** Frequency ของแต่ละ failure
2. **เส้น (ขวา):** Cumulative percentage
3. **80% line:** Pareto principle cut-off
4. **ลำดับ:** จากมากไปน้อย

#### **การแปลความหมาย:**
- **Top 3 failures = 80% ของปัญหา**
- **แก้ไข 3 อันดับแรก** = แก้ปัญหา 80%
- **Focus resources** ที่ high-impact items

#### **Quality Improvement Priority:**
1. **CHG bath compliance** - 35% of failures
2. **Antibiotic timing** - 28% of failures  
3. **Temperature management** - 17% of failures

---

## 📊 **Section 7: Interactive และ Drill-down Features**

### **Real-time Updates:**
- **Auto-refresh:** ทุก 15 นาที
- **Data validation:** Real-time error checking
- **Alert notifications:** เมื่อมี outliers หรือ trends ผิดปกติ

### **Filtering Capabilities:**
- **Time period:** เดือน, ไตรมาส, ปี
- **Patient demographics:** อายุ, เพศ, comorbidities
- **Risk levels:** Low, medium, high risk groups
- **Outcomes:** SSI vs non-SSI cases

### **Export Functions:**
- **PDF reports:** สำหรับ presentations
- **Excel data:** สำหรับ further analysis
- **Image files:** Individual charts
- **Raw data:** CSV format

---

## 🎯 **Key Principles for Chart Interpretation**

### **1. Context is Critical:**
- เสมอดู **เป้าหมาย/benchmark** ก่อน
- เปรียบเทียบกับ **national standards**
- พิจารณา **patient population** characteristics

### **2. Look for Patterns:**
- **Trends over time** - เพิ่มขึ้น/ลดลง
- **Seasonal variations** - ช่วงเวลาเฉพาะ
- **Correlations** - factors ที่เกี่ยวข้อง

### **3. Statistical Significance:**
- ดู **confidence intervals**
- พิจารณา **sample size**
- **P-values** สำหรับ comparisons

### **4. Clinical Relevance:**
- **Effect size** vs statistical significance
- **Clinical threshold** values
- **Actionable insights** ที่ใช้ได้จริง

### **5. Quality Improvement Focus:**
- ระบุ **improvement opportunities**
- **Prioritize interventions** based on impact
- **Monitor progress** ด้วย metrics

---

## 📈 **Summary: Key Messages for Each Chart Type**

### **Demographics Charts → Risk Profile Understanding**
### **Compliance Charts → Process Performance Monitoring**  
### **Outcomes Charts → Impact Assessment**
### **Root Cause Charts → Problem Identification**
### **Correlation Charts → Risk Factor Validation**

**การใช้งานทั้งหมดนี้ร่วมกัน = Comprehensive quality improvement program**