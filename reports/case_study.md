# Integrated Data Case Study

## Problem

Koordinator üçün internship müraciətlərinin vəziyyətini və əsas göstəricilərini analiz edən məlumat əsaslı hesabat hazırlanmalıdır.

Məqsəd müraciət datasını təmizləmək, əsas KPI göstəricilərini hesablamaq, vizual analiz aparmaq və qərarverməni dəstəkləyən nəticələr təqdim etməkdir.

---

## İstifadəçi

Bu analiz internship proqramını idarə edən koordinator üçün hazırlanmışdır.

---

## Biznes sualı

İnternship müraciətlərinin nəticələrini analiz edərək müraciətlərin vəziyyətini, proqramlara marağı və əsas göstəriciləri müəyyən etmək.

---

## Yoxlanacaq nəticələr

- Müraciətlərin status bölgüsü
- Proqramlara maraq səviyyəsi
- Score göstəricilərinin statuslarla əlaqəsi
- Zaman üzrə müraciət dəyişimi
- Data keyfiyyəti problemləri

---

# Data Pipeline

Analiz prosesi aşağıdakı mərhələlərdən ibarətdir:

```
raw.csv
   ↓
Data Cleaning (Python / pandas)
   ↓
Data Validation
   ↓
SQL KPI Analysis
   ↓
Visualization
   ↓
Business Insights
```

---

# Hipotezlər

1. Proqramlar arasında müraciət sayı fərqlənir.

2. Yüksək score göstəricisi qəbul statusu ilə müəyyən əlaqəyə sahib ola bilər.

3. Data keyfiyyəti problemləri analiz nəticələrinə təsir göstərə bilər.

---

# Data Quality Analysis

Yoxlanılmış məsələlər:

- Missing values
- Duplicate records
- Data types

## Nəticə

- `created_at` sütununda 10 boş dəyər müəyyən edilmişdir.
- Duplicate məlumat aşkar edilməmişdir.
- Digər əsas sütunlarda struktur problemi müşahidə edilməmişdir.

---

# KPI Analysis

Əsas KPI nəticələri SQL sorğuları vasitəsilə hesablanmışdır.

| KPI | Nəticə |
|-|-|
| Ümumi müraciət sayı | 100 |
| Orta score | 76.53 |
| Qəbul faizi | 34% |
| Rədd faizi | 36% |
| Gözləmə faizi | 30% |

İstifadə olunan SQL sorğuları:

`sql/kpi_queries.sql`

---

# Comparative Analysis

## Statuslara görə orta score

| Status | Ortalama score |
|-|-|
| ACCEPTED | 77.41 |
| REJECTED | 76.17 |
| PENDING | 75.97 |

## Nəticə

Accepted qrupunun orta score göstəricisi digər qruplardan bir qədər yüksək olmuşdur.

Lakin fərq çox kiçik olduğu üçün yalnız score göstəricisinin qəbul qərarının əsas səbəbi olduğunu demək mümkün deyil.

---

# Vizual Analiz

Hazırlanmış qrafiklər:

- Status Distribution
- Program Distribution
- Applications Over Time
- Acceptance Rate by Program
- Average Score by Status

Vizual analiz nəticəsində:

- AI Automation proqramı ən çox müraciət alan istiqamət olmuşdur.
- Müraciətlərin zaman üzrə dəyişimi araşdırılmışdır.
- Proqramlar üzrə qəbul faizləri müqayisə edilmişdir.

---

# Exception Analysis

## 1. Yüksək score alıb rədd olunan müraciətlər

Yüksək score göstəricisinə baxmayaraq REJECTED statusunda olan müraciətlər yoxlanılmışdır.

Bu hallar qəbul qərarlarının yalnız score əsasında verilmədiyini göstərir.

---

## 2. Tarixi olmayan müraciətlər

`created_at` sütununda boş olan müraciətlər müəyyən edilmişdir.

Bu məlumatlar zaman üzrə analizlərdə məhdudiyyət yarada bilər.

---

# Məhdudiyyətlər

- Dataset sintetik məlumatlardan ibarətdir.
- Nümunə sayı məhduddur.
- Analiz yalnız mövcud sütunlar əsasında aparılmışdır.
- Nəticələr səbəb-nəticə əlaqəsini sübut etmir.
- Real qəbul prosesində əlavə faktorlar mövcud ola bilər.

---

# Öyrənilənlər

Bu layihə zamanı data cleaning, data validation, SQL KPI analizi, vizuallaşdırma və nəticələrin biznes dili ilə təqdim edilməsi bacarıqları inkişaf etdirilmişdir.

Analiz nəticələrinin düzgün şərh edilməsinin və məlumat məhdudiyyətlərinin qeyd edilməsinin vacibliyi öyrənilmişdir.
