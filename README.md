# MA'LUMOTLAR OQIMI DIAGRAMMALARI VA TIZIM JARAYONLARI

**Loyiha:** O'quv Markazi Ma'lumotlar Bazasi Tizimi  
**Maqsad:** Tizim jarayonlari va ma'lumotlar oqimini vizualizatsiya qilish  
**Sana:** 2026-yil 25-yanvar  
**Versiya:** 1.0

---

## MUNDARIJA

1. [Ma'lumotlar Oqimi Diagrammalari (DFD)](#1-malumotlar-oqimi-diagrammalari-dfd)
2. [Tizim Jarayonlari Blok-Sxemalari](#2-tizim-jarayonlari-blok-sxemalari)
3. [Biznes Jarayonlar Diagrammalari](#3-biznes-jarayonlar-diagrammalari)
4. [Ma'lumotlar Transformatsiyasi](#4-malumotlar-transformatsiyasi)

---

## 1. MA'LUMOTLAR OQIMI DIAGRAMMALARI (DFD)

### 1.1 Kontekst Diagramma (Level 0)

**Maqsad:** Tizimning umumiy ko'rinishi va tashqi o'zaro ta'siri

```
┌─────────────────┐
│                 │
│   TALABALAR     │◄───────┐
│                 │         │
└─────────────────┘         │
         │                  │
         │ Ro'yxatdan       │ Davomat
         │ o'tish           │ Ma'lumotlari
         │                  │
         ▼                  │
┌──────────────────────────────────┐
│                                  │
│   O'QUV MARKAZI                  │
│   MA'LUMOTLAR BAZASI TIZIMI      │◄────── To'lov Ma'lumotlari
│                                  │
└──────────────────────────────────┘
         │                  ▲
         │ Guruh            │
         │ Ma'lumotlari     │ Kurs
         │                  │ Ma'lumotlari
         ▼                  │
┌─────────────────┐         │
│                 │         │
│  O'QITUVCHILAR  │─────────┘
│                 │
└─────────────────┘
         │
         │ Hisobotlar
         ▼
┌─────────────────┐
│                 │
│ ADMINISTRATOR   │
│                 │
└─────────────────┘
```

**Asosiy Komponentlar:**
- **Tashqi Ob'ektlar:** Talabalar, O'qituvchilar, Administrator, Moliya bo'limi
- **Tizim:** O'quv Markazi Ma'lumotlar Bazasi
- **Ma'lumotlar Oqimi:** Ikki tomonlama aloqa

---

### 1.2 Level 1 DFD - Asosiy Jarayonlar

```
                    ┌──────────────────┐
                    │                  │
    Talaba ────────►│  1.0 TALABA      │
    Ma'lumotlari    │  RO'YXATDAN      │
                    │  O'TKAZISH       │
                    └────────┬─────────┘
                             │
                             │ Talaba ID
                             ▼
                    ┌──────────────────┐
                    │                  │
    Guruh ─────────►│  2.0 ENROLLMENT  │
    Tanlash         │  JARAYONI        │
                    │                  │
                    └────────┬─────────┘
                             │
                             │ Enrollment ID
                             ▼
                    ┌──────────────────┐
    Davomat ───────►│                  │
    Belgilash       │  3.0 DAVOMAT     │────► Davomat
                    │  KUZATUVI        │      Hisoboti
                    └────────┬─────────┘
                             │
                             │ Davomat Ma'lumotlari
                             ▼
                    ┌──────────────────┐
    To'lov ────────►│                  │
    Qabul qilish    │  4.0 TO'LOV      │────► Moliyaviy
                    │  BOSHQARUVI      │      Hisobot
                    └────────┬─────────┘
                             │
                             │ Balans
                             ▼
                    ┌──────────────────┐
                    │                  │
                    │  5.0 AVTOMATIK   │────► Billing
                    │  BILLING         │      Natija
                    │                  │
                    └──────────────────┘
```

**Jarayonlar Tavsifi:**

| Jarayon | Kirish | Chiqish | Ma'lumotlar Bazasi |
|---------|--------|---------|-------------------|
| 1.0 Ro'yxatdan o'tkazish | Talaba ma'lumotlari | Student ID | Students |
| 2.0 Enrollment | Student ID, Group ID | Enrollment ID | Enrollments |
| 3.0 Davomat | Enrollment ID, Sana | Davomat hisoboti | Attendance |
| 4.0 To'lov | Student ID, Summa | Yangilangan balans | Transactions |
| 5.0 Billing | Enrollment ID | Yechilgan summa | MonthlyBilling |

---

### 1.3 Level 2 DFD - To'lov Jarayoni Detallari

```
┌─────────────────────────────────────────────────────────┐
│  4.0 TO'LOV BOSHQARUVI                                  │
│                                                          │
│  ┌──────────────┐      ┌──────────────┐                │
│  │              │      │              │                 │
│  │  4.1 TO'LOV  │─────►│  4.2 BALANS  │────► Transactions
│  │  QABUL QILISH│      │  YANGILASH   │      DB
│  │              │      │              │                 │
│  └──────┬───────┘      └──────┬───────┘                │
│         │                     │                         │
│         │ To'lov              │ Yangilangan            │
│         │ Ma'lumotlari        │ Balans                 │
│         │                     │                         │
│         ▼                     ▼                         │
│  ┌──────────────┐      ┌──────────────┐                │
│  │              │      │              │                 │
│  │  4.3 LOG     │      │  4.4 TRIGGER │                │
│  │  YARATISH    │      │  ISHGA       │                │
│  │              │      │  TUSHIRISH   │                │
│  └──────────────┘      └──────────────┘                │
│         │                     │                         │
│         └──────┬──────────────┘                         │
│                │                                        │
│                ▼                                        │
│         FinancialRecords                               │
│         DB                                             │
└─────────────────────────────────────────────────────────┘
```

**Sub-jarayonlar:**
- **4.1:** To'lov ma'lumotlarini validatsiya qilish
- **4.2:** Student balansini atomik yangilash
- **4.3:** Audit log yozuvini yaratish
- **4.4:** fn_AfterPayment() trigger ishga tushirish

---

## 2. TIZIM JARAYONLARI BLOK-SXEMALARI

### 2.1 Talabani Ro'yxatdan O'tkazish

```
                START
                  │
                  ▼
        ┌─────────────────┐
        │ Talaba          │
        │ Ma'lumotlarini  │
        │ Kiritish        │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Email UNIQUE    │
        │ mi?             │
        └────────┬────────┘
                 │
         ┌───────┴───────┐
         │               │
        Da              Yo'q
         │               │
         │               ▼
         │      ┌─────────────────┐
         │      │ XATOLIK:        │
         │      │ Email allaqachon│
         │      │ mavjud          │
         │      └─────────────────┘
         │               │
         │               ▼
         │              END
         │
         ▼
┌─────────────────┐
│ BirthDate <     │
│ CURRENT_DATE?   │
└────────┬────────┘
         │
   ┌─────┴─────┐
   │           │
  Da          Yo'q
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │ XATOLIK:        │
   │  │ Noto'g'ri sana  │
   │  └─────────────────┘
   │           │
   │           ▼
   │          END
   │
   ▼
┌─────────────────┐
│ Students        │
│ jadvaliga       │
│ INSERT          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Student ID      │
│ qaytarish       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Tasdiqlash      │
│ xabari          │
└────────┬────────┘
         │
         ▼
        END
```

---

### 2.2 Enrollment Jarayoni

```
                START
                  │
                  ▼
        ┌─────────────────┐
        │ Student ID va   │
        │ Group ID olish  │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Talaba allaqachon│
        │ bu guruhda?     │
        └────────┬────────┘
                 │
         ┌───────┴───────┐
         │               │
        Ha              Yo'q
         │               │
         ▼               │
┌─────────────────┐      │
│ XATOLIK:        │      │
│ Dublikat        │      │
│ enrollment      │      │
└─────────────────┘      │
         │               │
         ▼               │
        END              │
                         │
                         ▼
                ┌─────────────────┐
                │ Guruh sig'imi   │
                │ yetarli?        │
                └────────┬────────┘
                         │
                 ┌───────┴───────┐
                 │               │
                Ha              Yo'q
                 │               │
                 │               ▼
                 │      ┌─────────────────┐
                 │      │ OGOHLANTIRISH:  │
                 │      │ Guruh to'lgan   │
                 │      └─────────────────┘
                 │               │
                 │               ▼
                 │              END
                 │
                 ▼
        ┌─────────────────┐
        │ Enrollments ga  │
        │ INSERT          │
        │ NextBillDate =  │
        │ TODAY + 1 month │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ trg_Enrollment  │
        │ Billing ishga   │
        │ tushadi         │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Enrollment ID   │
        │ qaytarish       │
        └────────┬────────┘
                 │
                 ▼
                END
```

---

### 2.3 To'lov Qabul Qilish va Trigger

```
                START
                  │
                  ▼
        ┌─────────────────┐
        │ Student ID,     │
        │ Amount, Method  │
        │ olish           │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Amount > 0?     │
        └────────┬────────┘
                 │
         ┌───────┴───────┐
         │               │
        Ha              Yo'q
         │               │
         │               ▼
         │      ┌─────────────────┐
         │      │ XATOLIK:        │
         │      │ CHECK constraint│
         │      │ buzildi         │
         │      └─────────────────┘
         │               │
         │               ▼
         │              END
         │
         ▼
┌─────────────────┐
│ BEGIN           │
│ TRANSACTION     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Transactions ga │
│ INSERT          │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ trg_AfterPayment│
│ TRIGGER ishga   │
│ tushadi         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ fn_AfterPayment │
│ funksiyasi      │
│ bajariladi      │
└────────┬────────┘
         │
         ├──────────────────────┐
         │                      │
         ▼                      ▼
┌─────────────────┐    ┌─────────────────┐
│ Students.       │    │ FinancialRecords│
│ AccountBalance  │    │ ga INSERT       │
│ += Amount       │    │ (Audit Log)     │
└────────┬────────┘    └────────┬────────┘
         │                      │
         └──────────┬───────────┘
                    │
                    ▼
           ┌─────────────────┐
           │ COMMIT          │
           │ TRANSACTION     │
           └────────┬────────┘
                    │
                    ▼
           ┌─────────────────┐
           │ Yangilangan     │
           │ balansni        │
           │ qaytarish       │
           └────────┬────────┘
                    │
                    ▼
                   END
```

---

### 2.4 Avtomatik Oylik To'lov (Billing)

```
                START
                  │
                  ▼
        ┌─────────────────┐
        │ Davomat         │
        │ belgilash       │
        │ (INSERT Attend.)│
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ BEFORE INSERT   │
        │ TRIGGER         │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ fn_CheckMonthly │
        │ Billing()       │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ NextBillDate <=  │
        │ CURRENT_DATE?   │
        └────────┬────────┘
                 │
         ┌───────┴───────┐
         │               │
        Ha              Yo'q
         │               │
         │               ▼
         │      ┌─────────────────┐
         │      │ Billing kerak   │
         │      │ emas, davom     │
         │      │ etish           │
         │      └─────────────────┘
         │               │
         │               ▼
         │      [Attendance INSERT]
         │               │
         │               ▼
         │              END
         │
         ▼
┌─────────────────┐
│ Enrollment,     │
│ Student,        │
│ Course          │
│ ma'lumotlarini  │
│ olish           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ MonthlyRate     │
│ olish           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ AccountBalance  │
│ yetarli?        │
└────────┬────────┘
         │
   ┌─────┴─────┐
   │           │
  Ha          Yo'q
   │           │
   │           ▼
   │  ┌─────────────────┐
   │  │ Balans manfiy   │
   │  │ bo'ladi (qarz)  │
   │  │ lekin davom     │
   │  └────────┬────────┘
   │           │
   └───────────┘
         │
         ▼
┌─────────────────┐
│ Students.       │
│ AccountBalance  │
│ -= MonthlyRate  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ MonthlyBilling  │
│ ga INSERT       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ FinancialRecords│
│ ga INSERT       │
│ (Type='Monthly  │
│ Fee')           │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ NextBillDate    │
│ = NextBillDate  │
│ + 1 month       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Davomat         │
│ belgilash davom │
│ etadi           │
└────────┬────────┘
         │
         ▼
        END
```

---

### 2.5 Erta Tark Etish va Qaytarish (Refund)

```
                START
                  │
                  ▼
        ┌─────────────────┐
        │ sp_EarlyExit    │
        │ Recalculate()   │
        │ chaqirish       │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Enrollment      │
        │ ma'lumotlarini  │
        │ olish           │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ MonthlyRate va  │
        │ SessionRate     │
        │ olish           │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Qatnashgan      │
        │ darslar sonini  │
        │ hisoblash       │
        │ (Status='Keldi' │
        │  OR 'Kechikdi') │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Qaytarish =     │
        │ MonthlyRate -   │
        │ (Count *        │
        │  SessionRate)   │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Qaytarish > 0?  │
        └────────┬────────┘
                 │
         ┌───────┴───────┐
         │               │
        Ha              Yo'q
         │               │
         │               ▼
         │      ┌─────────────────┐
         │      │ Qaytarish yo'q  │
         │      │ (Hamma to'langan│
         │      │  yoki ortiq     │
         │      │  o'qilgan)      │
         │      └─────────────────┘
         │               │
         │               ▼
         │              END
         │
         ▼
┌─────────────────┐
│ AccountBalance  │
│ += Refund       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ FinancialRecords│
│ ga INSERT       │
│ Type=           │
│ 'Adjustment'    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Enrollment      │
│ ActiveStatus =  │
│ FALSE           │
└────────┬────────┘
         │
         ▼
        END
```

---

## 3. BIZNES JARAYONLAR DIAGRAMMALARI

### 3.1 Talaba Hayot Sikli

```
┌─────────────┐
│             │
│ RO'YXATDAN  │
│ O'TISH      │
│             │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│             │
│ GURUHGA     │
│ YOZILISH    │
│ (Enrollment)│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│             │
│ DAVOMAT     │
│ BOSHLASH    │
│             │
└──────┬──────┘
       │
       ├──────────┐
       │          │
       ▼          ▼
┌─────────┐  ┌─────────┐
│ TO'LOV  │  │ OYLIK   │
│ QILISH  │  │ BILLING │
│         │  │         │
└────┬────┘  └────┬────┘
     │            │
     └─────┬──────┘
           │
           ▼
    ┌─────────────┐
    │             │
    │ KURSNI      │
    │ TUGATISH    │
    │             │
    └──────┬──────┘
           │
     ┌─────┴─────┐
     │           │
     ▼           ▼
┌─────────┐  ┌─────────┐
│ SERTIFI-│  │ ERTA    │
│ KAT     │  │ TARK    │
│ OLISH   │  │ ETISH   │
└─────────┘  └────┬────┘
                  │
                  ▼
             ┌─────────┐
             │ REFUND  │
             │ OLISH   │
             └─────────┘
```

---

### 3.2 To'lov va Billing Munosabatlari

```
                To'lov Qilish
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
   ┌────────┐   ┌────────┐   ┌────────┐
   │ Cash   │   │ Card   │   │ Online │
   └───┬────┘   └───┬────┘   └───┬────┘
       │            │            │
       └────────┬───┴────────────┘
                │
                ▼
        ┌───────────────┐
        │ Transactions  │
        │    INSERT     │
        └───────┬───────┘
                │
                ▼ (Trigger)
        ┌───────────────┐
        │ AccountBalance│
        │    UPDATE     │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ FinancialRec. │
        │     INSERT    │
        └───────┬───────┘
                │
                ▼
            [Complete]


                Avtomatik Billing
                      │
        ┌─────────────┼─────────────┐
        │                           │
        ▼                           │
   ┌──────────┐                     │
   │ Davomat  │                     │
   │ Belgilash│                     │
   └────┬─────┘                     │
        │                           │
        ▼ (BEFORE Trigger)          │
   ┌──────────┐                     │
   │ NextBill │                     │
   │ Check    │                     │
   └────┬─────┘                     │
        │                           │
  ┌─────┴─────┐                     │
  │           │                     │
 Da          Yo'q                   │
  │           │                     │
  │           └─────────────────────┘
  │                                 │
  ▼                                 ▼
┌──────────┐                   [Skip Billing]
│ Billing  │
│ Process  │
└────┬─────┘
     │
     ├─────────────┬─────────────┐
     │             │             │
     ▼             ▼             ▼
┌─────────┐  ┌─────────┐  ┌─────────┐
│ Balance │  │ Monthly │  │ Next    │
│ Deduct  │  │ Billing │  │ Bill    │
│         │  │ Log     │  │ Date+1M │
└─────────┘  └─────────┘  └─────────┘
```

---

## 4. MA'LUMOTLAR TRANSFORMATSIYASI

### 4.1 Input → Processing → Output

```
┌──────────────────────────────────────────────┐
│  INPUT                                       │
├──────────────────────────────────────────────┤
│                                              │
│  • Talaba ma'lumotlari (raw data)           │
│  • To'lov ma'lumotlari                       │
│  • Davomat belgilari                         │
│  • Guruh tanlovlari                          │
│                                              │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│  PROCESSING (DATABASE LAYER)                 │
├──────────────────────────────────────────────┤
│                                              │
│  ┌─────────────────────────────────────┐    │
│  │ 1. VALIDATSIYA                      │    │
│  │    • CHECK constraints              │    │
│  │    • UNIQUE constraints              │    │
│  │    • Foreign Keys                    │    │
│  └─────────────────────────────────────┘    │
│               │                              │
│               ▼                              │
│  ┌─────────────────────────────────────┐    │
│  │ 2. TRANSFORMATSIYA                  │    │
│  │    • Normalizatsiya (3NF)           │    │
│  │    • Data enrichment                 │    │
│  │    • Calculated fields               │    │
│  └─────────────────────────────────────┘    │
│               │                              │
│               ▼                              │
│  ┌─────────────────────────────────────┐    │
│  │ 3. BIZNES LOGIKA                    │    │
│  │    • Triggers                        │    │
│  │    • Stored Procedures               │    │
│  │    • Functions                       │    │
│  └─────────────────────────────────────┘    │
│               │                              │
│               ▼                              │
│  ┌─────────────────────────────────────┐    │
│  │ 4. SAQLASH                          │    │
│  │    • ACID transactions               │    │
│  │    • Audit logging                   │    │
│  │    • Data persistence                │    │
│  └─────────────────────────────────────┘    │
│                                              │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│  OUTPUT                                      │
├──────────────────────────────────────────────┤
│                                              │
│  • Hisobotlar                                │
│  • Statistika                                │
│  • Moliyaviy xulosalar                       │
│  • Davomat tahlili                           │
│  • Tasdiqlash xabarlari                      │
│                                              │
└──────────────────────────────────────────────┘
```

---

### 4.2 Ma'lumotlar Oqimi Yo'nalishlari

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  TASHQI DUNYO        DATABASE         NATIJALAR    │
│                                                     │
│  ┌──────────┐        ┌──────────┐    ┌──────────┐ │
│  │          │  READ  │          │    │          │ │
│  │  WEB/    │───────►│ Students │───►│ Ro'yxat  │ │
│  │  MOBILE  │        │          │    │          │ │
│  │  APP     │        └──────────┘    └──────────┘ │
│  │          │                                      │
│  │          │  WRITE ┌──────────┐    ┌──────────┐ │
│  │          │───────►│ Transac- │───►│ Balans   │ │
│  │          │        │ tions    │    │ Update   │ │
│  └──────────┘        └──────────┘    └──────────┘ │
│                             │                      │
│                             │ TRIGGER              │
│                             ▼                      │
│                      ┌──────────┐    ┌──────────┐ │
│                      │ Financial│───►│ Audit    │ │
│                      │ Records  │    │ Trail    │ │
│                      └──────────┘    └──────────┘ │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 5. INTEGRATSIYA NUQTALARI

### 5.1 Tizim Komponentlari Integratsiyasi

```
┌────────────────────────────────────────────────────┐
│                                                    │
│                 FRONTEND LAYER                     │
│        (Web App / Mobile App / Desktop)            │
│                                                    │
└──────────────────┬─────────────────────────────────┘
                   │
                   │ API Requests
                   │ (REST/GraphQL)
                   ▼
┌────────────────────────────────────────────────────┐
│                                                    │
│              APPLICATION LAYER                     │
│         (Business Logic / Validation)              │
│                                                    │
└──────────────────┬─────────────────────────────────┘
                   │
                   │ SQL Queries
                   │ Stored Procedure Calls
                   ▼
┌────────────────────────────────────────────────────┐
│                                                    │
│               DATABASE LAYER                       │
│         ┌──────────────────────────────┐           │
│         │   PostgreSQL Database        │           │
│         │                              │           │
│         │  • Tables (16)               │           │
│         │  • Triggers (4)              │           │
│         │  • Functions (7)             │           │
│         │  • Procedures (3)            │           │
│         │                              │           │
│         └──────────────────────────────┘           │
│                                                    │
└──────────────────┬─────────────────────────────────┘
                   │
                   │ Results / Notifications
                   ▼
┌────────────────────────────────────────────────────┐
│                                                    │
│              NOTIFICATION LAYER                    │
│         (Email / SMS / Push Notifications)         │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## 6. XATOLIKLAR BILAN ISHLASH

### 6.1 Xatolik Qayta Ishlash Sxemasi

```
        User Action
             │
             ▼
    ┌────────────────┐
    │  TRY           │
    │  Operation     │
    └────────┬───────┘
             │
      ┌──────┴──────┐
      │             │
   Success       Error
      │             │
      │             ▼
      │    ┌────────────────┐
      │    │  CATCH         │
      │    │  Exception     │
      │    └────────┬───────┘
      │             │
      │             ├─── CHECK Violation
      │             │         │
      │             │         ▼
      │             │    "Noto'g'ri qiymat"
      │             │
      │             ├─── UNIQUE Violation
      │             │         │
      │             │         ▼
      │             │    "Dublikat yozuv"
      │             │
      │             ├─── FK Violation
      │             │         │
      │             │         ▼
      │             │    "Bog'langan ma'lumot"
      │             │
      │             └─── Other
      │                     │
      │                     ▼
      │                "Umumiy xatolik"
      │
      ▼
 ┌────────────────┐
 │  ROLLBACK      │
 │  Transaction   │
 └────────┬───────┘
          │
          ▼
 ┌────────────────┐
 │  Log Error     │
 └────────┬───────┘
          │
          ▼
 ┌────────────────┐
 │  Return Error  │
 │  Message       │
 └────────────────┘
```

---

## 7. XULOSALAR

### 7.1 Asosiy Yo'nalishlar

| Yo'nalish | Tavsif | Diagramma |
|-----------|--------|-----------|
| **Ma'lumotlar Oqimi** | Tizim orqali ma'lumotlarning harakati | DFD Level 0-2 |
| **Jarayonlar** | Biznes logikasining bajarilishi | Blok-sxemalar |
| **Integratsiya** | Tizim komponentlari o'zaro aloqasi | Arxitektura diagrammasi |
| **Xatoliklar** | Exception handling va logging | Xatolik qayta ishlash |

### 7.2 Foydalanish Bo'yicha Tavsiyalar

1. **DFD** - Tizimning umumiy ko'rinishini tushunish uchun
2. **Blok-sxemalar** - Aniq jarayonlarni tushunish uchun
3. **Integratsiya diagrammalari** - Arxitekturani rejalashtirish uchun
4. **Xatolik sxemalari** - Debugging va monitoring uchun

---

**Hujjat oxiri**

*Ushbu hujjat BTEC Higher National topshiriq talablariga muvofiq tayyorlangan.*
