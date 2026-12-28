# สรุป SQL Actual และรายงาน BAAC ประจำวันที่ 28 ธันวาคม 2569

## เอาผลจากไฟล์ต้นทางมาออกรายงานได้ไหม?

**ได้ครับ ผล SELECT ของแต่ละกลุ่มมีคอลัมน์ที่รายงานกลุ่มเดียวกันต้องใช้เป็นข้อมูลหลักครบ** แต่ SQL รายงานฉบับปัจจุบันอ่านจากตาราง Actual อยู่ ถ้าจะให้รายงานอ่านผล SELECT ต้นทางโดยตรง ต้องแก้ `FROM` ให้ชี้ไปที่ผลชุดนั้น

| ชุดข้อมูลต้นทาง | ส่งให้รายงาน |
|---|---|
| ผล SELECT จาก `1.PremiumActual` (18 ไฟล์) | รายงานเบี้ย Premium |
| ผล SELECT จาก `2.RefundActual` (4 ไฟล์) | รายงานคืนเบี้ย Refund |
| ผล SELECT จาก `3.ClaimActual` (6 ไฟล์) | รายงานสินไหม Claim |

ตัวอย่างรายงานเบี้ย ผลจากไฟล์ Premium มีเลขกรมธรรม์ ยอดเบี้ย และรหัสบริษัทอยู่แล้ว ให้รายงานอ่านผลชุดนี้แทน `ReinsurancePremiumActual` ที่ `FROM` จากนั้นรายงานใช้ `JOIN` เดิมเพื่อเติมชื่อบริษัทและวันเกิด และใช้ `WHERE` เดิมเพื่อเลือกวันที่รอบ บริษัท และแผนที่ต้องการ

ถ้าจะรวมหลายไฟล์ในกลุ่มเป็นชุดเดียว ให้ตั้งชื่อคอลัมน์ที่ 27 ของ Premium ให้ตรงกัน และตั้งชื่อคอลัมน์สุดท้ายของ Refund เป็น `ReinsuranceDataEventID` หากวิธีที่ใช้รวมผลต้องการชื่อทุกคอลัมน์ จุดเหล่านี้อยู่ในตารางผลตรวจด้านล่าง

ผลตรวจนี้ยืนยันว่าคอลัมน์หลักมีครบจากการอ่าน SQL ส่วนจำนวนแถวและยอดเงินว่าจะตรงกับรายงานเดิมหรือไม่ยังไม่ได้ทดสอบ

## ผลเทียบคอลัมน์ของ SQL ต้นทาง

ตรวจ SELECT หลักรวม 28 ไฟล์ โดยเทียบจำนวน ชื่อ และลำดับคอลัมน์ภายในแต่ละกลุ่ม

| กลุ่ม | จำนวนไฟล์ | คอลัมน์ต่อไฟล์ | ผลตรวจ |
|---|---:|---:|---|
| `1.PremiumActual` | 18 | 42 | ตรงกัน 41 ตำแหน่ง คอลัมน์ที่ 27 ของ [Loan / 1.CreateNewLife.sql](1.PremiumActual/1.CreatePremiumActualLoan/1.CreateNewLife.sql#L29) ใช้ `PremiumAccidentRatio` อีก 17 ไฟล์ใช้ `PremiumAccidentRatioBase` |
| `2.RefundActual` | 4 | 40 | ตรงกันทุกตำแหน่ง คอลัมน์สุดท้ายเป็น `@ReinsuranceDataEventID` โดยไม่มี alias |
| `3.ClaimActual` | 6 | 50 | ชื่อและลำดับตรงกันทุกตำแหน่ง |

## ความสัมพันธ์ระหว่าง SQL ต้นทางกับรายงาน

| ไฟล์รายงานใน `Script+ประกันภัยต่อ+Actual` | ตารางหลักของรายงาน | ที่มาของข้อมูล |
|---|---|---|
| `ReinsurancePremiumActualReport.sql` | `ReinsurancePremiumActual` | สอดคล้องกับ output ของ `1.PremiumActual` เช่น ยอดเบี้ย เบี้ยส่งต่อ และยอดสุทธิ |
| `ReinsuranceRefundActualReport.sql` | `ReinsuranceRefundActual` | สอดคล้องกับ output ของ `2.RefundActual` ซึ่งอ่านรายการยกเลิกและอ้างอิงเบี้ยเดิมจาก `ReinsurancePremiumActual` |
| `ReinsuranceClaimActualReport.sql` | `ReinsuranceClaimActual` | สอดคล้องกับ output ของ `3.ClaimActual` ซึ่งอ่านรายการสินไหมหรือชดเชยรายได้และอ้างอิงเบี้ยเดิมจาก `ReinsurancePremiumActual` |

เมื่อใช้ผล SELECT ต้นทางเป็น input ให้เปลี่ยนแหล่งข้อมูลหลัก `g` ของรายงานแต่ละตัวตามตารางสรุปด้านบน เงื่อนไขตรวจรายการซ้ำใน SQL ต้นทางยังมีผล และ SQL ต้นทางของ Refund กับ Claim ยังอ้างอิง `ReinsurancePremiumActual` สำหรับข้อมูลเบี้ยเดิม จึงควรแยกการเตรียมผลต้นทางออกจากการนำผลไปแสดงในรายงาน

## คอลัมน์ที่เพิ่มในรายงาน

| รายงาน | คอลัมน์ที่เพิ่ม | วิธีได้ค่า |
|---|---|---|
| ทั้ง 3 | `RowNum` | สร้างด้วย `ROW_NUMBER()` จากแถวในผลลัพธ์ |
| ทั้ง 3 | `ReinsuranceContractTypeName`, `ReinsuranceCompanyName`, `ReinsuranceContractName`, `TitleName`, `GenderName`, `ReinsuranceDataFromName` | ใช้ ID หรือรหัสจากข้อมูลเดิมไป JOIN ตารางอ้างอิง เช่น `TitleCode` ไปอ่าน `Title.TitleName` |
| ทั้ง 3 | `ConfirmDate` | อ่านจาก `ReinsuranceProcess` ด้วยวันที่รอบ บริษัท และประเภทข้อมูล 1 = เบี้ย, 2 = คืนเบี้ย, 3 = สินไหม |
| ทั้ง 3 | `BirthDate` | ใช้ `PolicyNo` ค้นจากตารางกรมธรรม์ แล้วเลือกค่าแรกที่มีตามลำดับ Loan, Saving, Association |
| Premium | `PolicyStatusName` | ใช้ `PolicyStatus` ไปอ่านชื่อจาก `AssuranceStatus` |
| Premium, Refund | `ReinsuranceTransactionTypeName` | ใช้ `ReinsuranceTransactionTypeID` ไปอ่านชื่อจาก `ReinsuranceTransactionType` |
| Refund | `ReinsuranceCoverageTypeName` | ใช้ `ReinsuranceCoverageTypeID` ไปอ่านชื่อจาก `ReinsuranceCoverageType` |
| Refund | ค่า `Decline` / `Claim` (ไม่มี alias) | ใช้ CASE จาก `RefundReinsuranceDataFromID` ในข้อมูลเดิม ค่า 1 แสดง Decline กรณีอื่นแสดง Claim |
| Claim | `ReinsuranceClaimTypeName` | ใช้ `ReinsuranceClaimTypeID` ไปอ่านชื่อจาก `ReinsuranceClaimType` |
| Claim | `ReasonLocation` | อ่านจาก `CompensateIncome` โดยใช้ `ReinsuranceClaimID` และเงื่อนไข JOIN ของรายงาน |

คอลัมน์ที่สร้างได้จากผล query เดิมโดยตรงคือ `RowNum` และค่า `Decline` / `Claim` ส่วนคอลัมน์อื่นในตารางข้างต้นต้องอาศัย JOIN เพิ่ม รวมคอลัมน์ที่เพิ่มเมื่อเทียบกับต้นทาง Premium 11, Refund 12 และ Claim 11

ในรายงาน Claim เงื่อนไข JOIN ของ `incomeSaving` และ `incomeAss` เหมือนกัน รวมถึงการอ้าง `saving.PolicyNo` ทั้งสองจุด จึงยังไม่ได้แยกการจับคู่ฝั่ง Association ตามชื่อ alias

## ตารางที่ JOIN เพิ่มในรายงาน

เมื่อใช้ผล SELECT ต้นทางเป็นตารางหลัก รายงานทั้งสามอ่านตารางเพิ่มเติมตามรายการด้านล่าง รวม **15 ตารางเมื่อไม่นับซ้ำข้ามรายงาน**

| ตาราง | Premium | Refund | Claim | ข้อมูลที่ใช้ในรายงาน |
|---|:---:|:---:|:---:|---|
| `Title` | ✓ | ✓ | ✓ | คำนำหน้าชื่อ |
| `Sex` | ✓ | ✓ | ✓ | ชื่อเพศ |
| `ReinsuranceContract` | ✓ | ✓ | ✓ | ชื่อสัญญา |
| `ReinsuranceCompany` | ✓ | ✓ | ✓ | ชื่อบริษัทประกันภัยต่อ |
| `ReinsuranceContractType` | ✓ | ✓ | ✓ | ชื่อประเภทสัญญา |
| `ReinsuranceDataFrom` | ✓ | ✓ | ✓ | ชื่อแหล่งที่มาของรายการ |
| `ReinsuranceTransactionType` | ✓ | ✓ | ✓* | ชื่อประเภทธุรกรรม |
| `ReinsuranceProcess` | ✓ | ✓ | ✓ | วันที่ยืนยัน `ConfirmDate` |
| `GroupInsuranceMember` | ✓ | ✓ | ✓ | วันเกิดฝั่ง Loan |
| `PersonalInsuranceSaving` | ✓ | ✓ | ✓ | วันเกิดฝั่ง Saving และใช้ `PolicyNo` ในเงื่อนไข JOIN ของ Claim |
| `AssociationApplication` | ✓ | ✓ | ✓ | วันเกิดฝั่ง Association |
| `AssuranceStatus` | ✓ | — | — | ชื่อสถานะกรมธรรม์ |
| `ReinsuranceCoverageType` | — | ✓ | ✓* | ชื่อประเภทความคุ้มครอง |
| `ReinsuranceClaimType` | — | — | ✓ | ชื่อประเภทสินไหม |
| `CompensateIncome` | — | — | ✓ | สถานที่เกิดเหตุ `ReasonLocation` |
| **รวมตารางต่อรายงาน** | **12** | **12** | **14** | |

\* ใน Claim มี JOIN สองตารางนี้อยู่ใน SQL เดิม แต่ SELECT ไม่ได้ใช้คอลัมน์จากสองตารางนี้ เมื่อนับเฉพาะตารางที่รายงาน Claim ใช้เพื่อให้ได้ข้อมูลแสดงผล จะเหลือ **12 ตาราง**

Claim มี **15 คำสั่ง JOIN** สำหรับ **14 ตาราง** เพราะ JOIN `CompensateIncome` สองครั้งด้วย alias `incomeSaving` และ `incomeAss` ส่วน Premium และ Refund มีอย่างละ **12 คำสั่ง JOIN**

## ความต่างของ WHERE

SQL ต้นทางคัดรายการเข้ารอบ Actual ส่วน SQL รายงานเลือกแถวที่มีอยู่ในตาราง Actual ตาม `DataDate = @DataDate`, `ReinsuranceCompanyID = @ReinsuranceCompany` และ `PlanCode = @PlanCode`

| กลุ่ม | เงื่อนไขต้นทาง | ตัวกรองเพิ่มเติมของรายงาน |
|---|---|---|
| Premium | ใช้ช่วง `@StartDate` ถึงก่อน `@EndDate` กับวันที่ที่เหมาะกับงาน เช่น วันอนุมัติ วันที่มีผลต่ออายุ หรือวันยืนยันอนุมัติสินไหม พร้อมเงื่อนไขเฉพาะไฟล์ เช่น สถานะกรมธรรม์และการตรวจรายการซ้ำ | `@PremiumCompensateIncomeType` ค่า 0 เปิดทุกค่า, ค่า 1 เลือก `PremiumCompensateIncome > 0`, ค่า 2 เลือก `PremiumCompensateIncome = 0` |
| Refund | คัดรายการยกเลิกจาก `ConfirmApproveDate >= @StartDate` และ `ConfirmApproveDate < @EndDate` พร้อมตรวจรายการที่มีแล้วด้วย `NOT EXISTS` | ใช้เงื่อนไขเดียวกับ Premium โดยตรวจ `PremiumCompensateIncome` |
| Claim | ใช้วันที่ตามประเภทสินไหม เช่น วันยืนยันอนุมัติชีวิตหรืออุบัติเหตุ วันอนุมัติกรณีสูญเสียอวัยวะ และ `RefundByDate` สำหรับชดเชยรายได้ พร้อมเงื่อนไขตามประเภทและการตรวจรายการซ้ำ | `@PremiumCompensateIncomeType` ค่า 0 เลือก `ReinsuranceClaimTypeID <> 5` และค่า 3 เลือก `ReinsuranceClaimTypeID = 5` |

ตัวอย่าง Refund คัดรายการเข้ารอบด้วย `ConfirmApproveDate` แล้วรายงานเลือกข้อมูลด้วย `DataDate` ของรอบนั้น วันที่สองตัวนี้จึงทำหน้าที่ต่างกัน
