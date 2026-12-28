# สรุป SQL Actual และรายงาน BAAC ประจำวันที่ 28 ธันวาคม 2569

## คำตอบสรุป

**ใช้ผล SELECT จาก SQL ต้นทางทั้ง 3 กลุ่มที่ตรวจ (รวม 28 ไฟล์) เป็น input ให้รายงาน Actual ทั้ง 3 ตัวได้ในระดับคอลัมน์** โดยรวมผลของไฟล์ที่เกี่ยวข้องภายในกลุ่มเดียวกัน แล้วปรับ FROM ของรายงานให้รับชุดผลลัพธ์นั้นแทนตาราง Actual เดิม เช่น ผ่าน CTE หรือตารางชั่วคราว โดยใช้ alias `g` ตามเดิม

| ผล SELECT ต้นทาง | ใช้เป็น input ของ | สิ่งที่ต้องจัดให้ตรง |
|---|---|---|
| `1.PremiumActual` | `ReinsurancePremiumActualReport.sql` | รายงานไม่ได้ใช้คอลัมน์ลำดับที่ 27 โดยตรง หากจะรวมผลหลายไฟล์ให้เป็นชุดเดียว ควรตั้งชื่อคอลัมน์นี้เป็น `PremiumAccidentRatioBase` ให้ตรงกัน |
| `2.RefundActual` | `ReinsuranceRefundActualReport.sql` | ชื่อและลำดับตรงกันในกลุ่ม หากใช้ CTE หรือตารางผลลัพธ์ที่ต้องตั้งชื่อคอลัมน์ ให้กำหนด alias `ReinsuranceDataEventID` ให้คอลัมน์สุดท้าย |
| `3.ClaimActual` | `ReinsuranceClaimActualReport.sql` | ชื่อและลำดับตรงกันในกลุ่ม และมี `ReinsuranceClaimID` กับ `ReinsuranceClaimDataFromID` ที่รายงานใช้ JOIN หา `ReasonLocation` |

ใช้ JOIN และ WHERE ของรายงานต่อได้ เช่น JOIN ชื่อบริษัทและวันเกิด จากนั้นกรองวันที่รอบ บริษัท และแผนตามพารามิเตอร์รายงาน การตรวจนี้ยืนยันความสอดคล้องของคอลัมน์จาก SQL ที่อ่าน ยังไม่ได้รันเทียบผลจริงกับรายงานเดิม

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

## ความต่างของ WHERE

SQL ต้นทางคัดรายการเข้ารอบ Actual ส่วน SQL รายงานเลือกแถวที่มีอยู่ในตาราง Actual ตาม `DataDate = @DataDate`, `ReinsuranceCompanyID = @ReinsuranceCompany` และ `PlanCode = @PlanCode`

| กลุ่ม | เงื่อนไขต้นทาง | ตัวกรองเพิ่มเติมของรายงาน |
|---|---|---|
| Premium | ใช้ช่วง `@StartDate` ถึงก่อน `@EndDate` กับวันที่ที่เหมาะกับงาน เช่น วันอนุมัติ วันที่มีผลต่ออายุ หรือวันยืนยันอนุมัติสินไหม พร้อมเงื่อนไขเฉพาะไฟล์ เช่น สถานะกรมธรรม์และการตรวจรายการซ้ำ | `@PremiumCompensateIncomeType` ค่า 0 เปิดทุกค่า, ค่า 1 เลือก `PremiumCompensateIncome > 0`, ค่า 2 เลือก `PremiumCompensateIncome = 0` |
| Refund | คัดรายการยกเลิกจาก `ConfirmApproveDate >= @StartDate` และ `ConfirmApproveDate < @EndDate` พร้อมตรวจรายการที่มีแล้วด้วย `NOT EXISTS` | ใช้เงื่อนไขเดียวกับ Premium โดยตรวจ `PremiumCompensateIncome` |
| Claim | ใช้วันที่ตามประเภทสินไหม เช่น วันยืนยันอนุมัติชีวิตหรืออุบัติเหตุ วันอนุมัติกรณีสูญเสียอวัยวะ และ `RefundByDate` สำหรับชดเชยรายได้ พร้อมเงื่อนไขตามประเภทและการตรวจรายการซ้ำ | `@PremiumCompensateIncomeType` ค่า 0 เลือก `ReinsuranceClaimTypeID <> 5` และค่า 3 เลือก `ReinsuranceClaimTypeID = 5` |

ตัวอย่าง Refund คัดรายการเข้ารอบด้วย `ConfirmApproveDate` แล้วรายงานเลือกข้อมูลด้วย `DataDate` ของรอบนั้น วันที่สองตัวนี้จึงทำหน้าที่ต่างกัน
