# ติดตามหย่อมคล้ายป่า คุ้งบางกะเจ้า / Bang Kachao Forest-like Patch Monitor

ติดตามหย่อมพื้นที่ที่มีลักษณะคล้ายป่าอนุรักษ์ใน **6 ตำบลของคุ้งบางกะเจ้า** อ.พระประแดง จ.สมุทรปราการ ปี **2017–2025**
ด้วย **AlphaEarth Satellite Embedding** (Google และ Google DeepMind) บน Google Earth Engine

Tracks forest-like patches in the 6 sub-districts of Bang Kachao, Phra Pradaeng, Samut Prakan, Thailand, from 2017 to 2025
with AlphaEarth Satellite Embeddings on Google Earth Engine. Google Cloud / Earth Engine project: **`ee-jamroon1`**.

- **เว็บไซต์ / Website:** `https://srichaichana.github.io/BangKachao_GreenArea/` (แผนที่ + รายงาน)
- **แอป Earth Engine / EE app:** `https://ee-jamroon1.projects.earthengine.app/view/bangkachao-aef-monitor`
- **โครงการก่อนหน้า / Companion project:** [bangkachao-gee-app](https://github.com/srichaichana/bangkachao-gee-app) (NDVI, LST, carbon 2015–2026)

## สองช่วงการวิเคราะห์ / Two analyses

| แถบในแอป / App tab | ช่วงเวลา | เทียบอะไร |
|---|---|---|
| ① ช่วงโครงการ OUR Khung BangKachao | แผน 5 ปี 2562–2566 (2019–2023) | ก่อน 2017–2018 · ระหว่าง 2019–2023 · ท้ายแผน 2022–2023 · หลังแผน 2024–2025 |
| ② ช่วงยาว / รอบทศวรรษ | 2017–2025 | เฉลี่ย 2017–2018 เทียบ 2024–2025 และแนวโน้มรายพิกเซล |

โครงการ OUR Khung BangKachao เปิดตัวโดยมูลนิธิชัยพัฒนา 24 กรกฎาคม 2561 ร่วมกับภาครัฐ เอกชน สถาบันการศึกษา วัด และชุมชน
แผน 5 ปี 2562–2566 เน้นเพิ่มและฟื้นฟูพื้นที่สีเขียว ควบคู่กับรายได้และการจัดการทรัพยากร

แอปมีตัวเลือก **ปรับระดับรายปีด้วยเซลล์ภาคสนาม N, E**: ปรับให้ค่าเฉลี่ยของเซลล์ N และ E ทุกปีเท่ากับปี 2024
ใช้ตรวจว่าการเปลี่ยนแปลงยังเหลืออยู่หรือไม่เมื่อตัดผลของข้อมูลรายปีออก

## วิธีการโดยย่อ / Method

| ขั้น / Step | รายละเอียด / Details |
|---|---|
| Embedding | `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL` ปี 2017–2025, 64 ค่าต่อพิกเซล 10 m |
| เวกเตอร์อ้างอิง / Reference vectors | ค่าเฉลี่ย embedding ปี 2024 ของเซลล์ภาคสนาม 20 m: ป่าอนุรักษ์ N (20 เซลล์) และสวนผสม E (14 เซลล์) ทำให้ยาว 1 |
| ดัชนี N−E / Index | `e · rN − e · rE` ค่าบวก = คล้ายป่า |
| เกณฑ์ / Threshold | 0.012 จากเซลล์ภาคสนามปี 2024 (balanced accuracy 0.97) ปรับได้ในแอป |
| พื้นที่บก / Land | ตัดน้ำด้วย JRC Global Surface Water v1.4 (เกิดน้ำ ≥ 50%) เหลือ 1,663 ha |
| การเปลี่ยนแปลง / Change | เฉลี่ย 2 ปีแรก (2017–2018) เทียบ 2 ปีสุดท้าย (2024–2025): คงเดิม เพิ่ม ลด และแนวโน้มรายพิกเซล |

ข้อมูลภาคสนาม 39 เซลล์ (118 ซับพล็อต, 11 แปลง) มาจากบทความ AGC คุ้งบางกะเจ้า (Table S1) และฝังไว้ใน `gee/app.js` แล้ว

## ผลหลัก / Key results

- embedding ทำนาย AGC ได้ไม่ดีเท่าตัวแปร 14 ตัวของบทความ (R² 0.31–0.34 เทียบกับ 0.63) และการรวมกันไม่ช่วย (ΔR² −0.03)
- ดัชนี N−E เรียงลำดับ AGC ได้ Spearman ρ 0.78 (กันแปลงออก) และสัมพันธ์กับความสูงเรือนยอด CHMv2 (ρ 0.86)
- พื้นที่คล้ายป่าทั้งคุ้ง 6.6–16.4% ของพื้นที่บก แกว่งพร้อมกันทุกตำบลในปีเดียวกัน การเปลี่ยนแปลงสุทธิ +12 ha (+7.4%) จึงยังสรุปไม่ได้
- บางกะเจ้าและบางกระสอบมีหย่อมคล้ายป่ามากที่สุดทุกปี
- ช่วงโครงการ: ทั้งคุ้ง 10.4% (ก่อน) → 15.3% (ท้ายแผน) → 10.7% (หลังแผน) แต่เซลล์ป่า N ก็สูงขึ้นในปีเดียวกัน ส่วนใหญ่จึงเป็นผลของข้อมูลรายปี บางกะเจ้า (+3.2) และทรงคนอง (+2.7 จุดร้อยละ) ยังสูงกว่าฐานหลังจบแผน

> ดัชนีเป็นตัวแทนความเป็นป่า **ไม่ใช่ปริมาณคาร์บอน** · ช่วงก่อนกฎกระทรวง พ.ศ. 2562 มีเพียง 3 ปี

## โครงสร้าง / Structure

```
BangKachao_GreenArea/
├── gee/app.js                         # Earth Engine App (ขอบเขต 6 ตำบล + เซลล์ภาคสนามฝังในโค้ด)
├── docs/index.html                    # หน้าแผนที่ (GitHub Pages) ฝังแอป GEE
├── docs/report.html                   # รายงานบนเว็บ (ส่วนที่ 1 โครงการ, ส่วนที่ 2 ทศวรรษ)
├── docs/report/*.pdf, *.docx          # รายงานฉบับเต็ม PDF และ Word
├── docs/slides/*.pdf, *.pptx          # สไลด์นำเสนอ PDF และ PowerPoint
├── docs/data/*.csv                    # ผลจาก notebook (สัดส่วนรายปี การเปลี่ยนแปลง ดัชนีที่เซลล์ภาคสนาม แบบจำลอง AGC)
├── docs/img/*.png                     # รูปจาก notebook
├── docs/vendor/chart.umd.min.js       # Chart.js 4.4.1 (MIT)
├── notebooks/AEF_BangKachao_AGC.ipynb # Colab: ทดสอบ embedding กับ AGC และวิเคราะห์การเปลี่ยนแปลง
└── boundary/bangkrachao_6tambon.geojson
```

## 1. เผยแพร่แอป Earth Engine / Publish the EE app

1. เปิด https://code.earthengine.google.com → **Scripts → NEW → File** ชื่อ `aef_monitor` วางโค้ดจาก `gee/app.js` → **Save** → **Run**
2. **Apps → NEW APP**
   - Project: `ee-jamroon1`
   - Name: `bangkachao-aef-monitor`
   - Source: สคริปต์ `aef_monitor`
   - Access: public → **Publish**
3. ถ้าตั้งชื่อแอปอื่น แก้ `APP_URL` ใน `docs/index.html`

แอปคำนวณทุกอย่างสดจาก Earth Engine ไม่ต้องอัปโหลดข้อมูล: เลือกปี เลือกตำบล ปรับเกณฑ์ คลิกแผนที่เพื่อดูกราฟรายปีของจุด และดาวน์โหลดตารางเป็น CSV

## 2. เปิด GitHub Pages

**Settings → Pages → Build and deployment → Deploy from a branch → `main` / `docs`** แล้วรอ 1–2 นาที

## 3. รัน notebook (ถ้าต้องการคำนวณใหม่)

เปิด `notebooks/AEF_BangKachao_AGC.ipynb` ใน Google Colab ใส่ `Table_S1_S2.xlsx` และ `bangkrachao.zip` ในโฟลเดอร์ Drive `AEF_BangKachao`
แล้วนำไฟล์ CSV ที่ได้ไปแทนใน `docs/data/`

## แหล่งข้อมูล / Data sources

- The AlphaEarth Foundations Satellite Embedding dataset is produced by Google and Google DeepMind (CC-BY 4.0).
- JRC Global Surface Water v1.4 (EC JRC / Google) · Copernicus Sentinel-2 (ESA) · Google Cloud Score+
- ขอบเขต 6 ตำบล: `Bangkrachao.shp` ของผู้วิจัย (ดูโครงการ bangkachao-gee-app)
