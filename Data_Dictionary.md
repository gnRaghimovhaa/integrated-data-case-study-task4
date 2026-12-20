# Data Dictionary

## Dataset haqqında

Bu dataset internship müraciətlərinin analiz edilməsi üçün istifadə olunur.

Analiz prosesi:

```text
raw.csv
   ↓
Data Cleaning
   ↓
clean_task6.csv
   ↓
SQL KPI və Visualization Analysis
```


Dataset faylı:

`clean_task6.csv`

Dataset 100 internship müraciətindən ibarətdir və aşağıdakı məlumat sahələrini əhatə edir:

- müraciət identifikatoru
- müraciət tarixi
- müraciət statusu
- namizəd balı
- proqram istiqaməti
- namizəd yaşı


## Sütunların təsviri

| Sütun adı | Data tipi | Təsvir | Nümunə |
|---|---|---|---|
| application_id | Integer | Hər müraciəti unikal müəyyən edən identifikator | 1 |
| created_at | Date | Müraciətin yaradılma tarixi | 2026-07-14 |
| status | String | Müraciətin cari vəziyyəti | ACCEPTED |
| score | Integer | Namizədin qiymətləndirmə balı | 95 |
| program | String | Müraciət edilən proqram istiqaməti | Data Analytics |
| age | Integer | Namizədin yaşı | 21 |


## Data Validation Rules

| Sütun | Yoxlama qaydası |
|---|---|
| application_id | Unikal dəyər olmalıdır |
| created_at | YYYY-MM-DD tarix formatında olmalıdır |
| status | ACCEPTED, REJECTED və PENDING dəyərlərindən ibarət olmalıdır |
| score | 0-100 aralığında olmalıdır |
| program | Təyin olunmuş proqram adlarından ibarət olmalıdır |
| age | Müsbət tam ədəd olmalıdır |


## Data Quality Findings

Yoxlamalar nəticəsində:

- `created_at` sütununda 10 boş dəyər aşkar edilmişdir.
- Duplicate `application_id` qeydə alınmamışdır.
- Digər əsas sütunlarda struktur problemi müşahidə edilməmişdir.


## Dataset Məhdudiyyətləri

- Dataset sintetik məlumatlardan ibarətdir və real istifadəçi davranışlarını tam əks etdirməyə bilər.
- Nümunə sayı məhduddur.
- Analiz yalnız mövcud sütunlar əsasında aparılmışdır.
- Nəticələr səbəb-nəticə əlaqəsi yaratmaq üçün istifadə edilmir.


