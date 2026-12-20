# Integrated Data Case Study

## Layihənin məqsədi

Bu layihədə internship müraciət məlumatları analiz edilərək koordinator üçün qərar dəstəyi yaradan nəticələr hazırlanmışdır.

Məqsəd müraciətlərin status vəziyyətini, proqramlara marağı, namizəd göstəricilərini və məlumat keyfiyyəti problemlərini müəyyən etməkdir.


## Biznes sualı

İnternship müraciətlərinin nəticələrini analiz edərək:

- hansı proqramların daha çox maraq gördüyünü,
- müraciət nəticələrinin necə paylandığını,
- score göstəricisinin statuslarla əlaqəsini

müəyyən etmək.


## Hipotezlər

### Hipotez 1
Bəzi proqram istiqamətləri digər proqramlardan daha çox müraciət alır.

### Hipotez 2
Daha yüksək score göstəricisinə malik müraciətlərin qəbul olunma ehtimalı daha yüksək ola bilər.

### Hipotez 3
Data keyfiyyəti problemləri analiz nəticələrinə təsir göstərə bilər.


# Analiz axını

```text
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



# 1. Raw Data

Mənbə məlumatı sintetik internship müraciət datasetindən ibarətdir.

Dataset sütunları:

- application_id
- created_at
- status
- score
- program
- age


# 2. Data Cleaning

Məlumat keyfiyyəti yoxlamaları aparılmışdır:

- boş dəyərlərin yoxlanması
- duplicate məlumatların yoxlanması
- sütun tiplərinin yoxlanması

Aşkar edilmiş əsas problem:

- `created_at` sütununda 10 boş dəyər


# 3. KPI Analizi

Əsas göstəricilər hesablanmışdır:

- Ümumi müraciət sayı
- Orta score göstəricisi
- Qəbul faizi
- Status bölgüsü
- Proqram bölgüsü


Nəticələr:

- Total Applications: 100
- Average Score: 76.53
- Acceptance Rate: 34%
- Rejection Rate: 36%
- Pending Rate: 30%


# 4. SQL KPI Analysis

Əsas KPI göstəriciləri SQL sorğuları vasitəsilə hesablanmışdır.


İstifadə olunan fayl:

```text
sql/kpi_queries.sql
```



SQL nəticələri Python/pandas analizləri ilə müqayisə edilmişdir.


# 5. Visualization

Analiz nəticələri aşağıdakı qrafiklərlə göstərilmişdir:

- Status Distribution
- Program Distribution
- Applications Over Time
- Acceptance Rate by Program
- Average Score by Status


# 6. Exception Analysis

Analiz zamanı xüsusi hallar yoxlanılmışdır:

### Yüksək score alıb reject olunan müraciətlər

Yüksək bal göstəricisinə baxmayaraq REJECTED statusunda olan müraciətlər müəyyən edilmişdir.

### Tarixi olmayan müraciətlər

`created_at` sütununda 10 boş dəyər aşkar edilmişdir.


# 7. Nəticələr

Analiz göstərmişdir ki:

- Ən çox müraciət AI Automation proqramına edilmişdir.
- Accepted müraciətlərin orta score göstəricisi digər statuslardan bir qədər yüksək olmuşdur.
- Score və qəbul statusu arasında müəyyən əlaqə müşahidə olunsa da, yalnız score əsasında qərar vermək mümkün deyil.


# Məhdudiyyətlər

- Dataset sintetik məlumatlardan ibarətdir.
- created_at sütununda boş məlumatlar mövcuddur.
- Nümunə sayı məhduddur.
- Analiz səbəb-nəticə əlaqəsini sübut etmir.
- Real qərarvermə üçün əlavə məlumat faktorları tələb oluna bilər.


# İstifadə olunan alətlər

- Python
- Pandas
- Matplotlib
- SQL
- Jupyter Notebook
- GitHub
- Visual Studio


# Layihə Strukturu

```text
task-4/
│
├── data/
│   └── clean_task6.csv
│
├── database/
│   ├── kpi.db
│   └── kpi_queries.sqbpro
│
├── screenshots/
│   ├── acceptance_rate_by_program.png
│   ├── applications_over_time.png
│   ├── average_score_by_application_status.png
│   │
│   └── sql_screenshots/
│       ├── acceptance_rate.png
│       ├── acceptance_rate_by_program.png
│       ├── applications_by_program.png
│       ├── applications_over_time.png
│       ├── average_score.png
│       ├── duplicate_check.png
│       ├── high_score_rejected.png
│       ├── highest_score.png
│       ├── kpi.png
│       ├── missing_created_at.png
│       ├── rejected_rate.png
│       └── status_distribution.png
│
├── sql/
│   ├── kpi_queries.sql
│   └── queries.sql
│
├── reports/
│   ├── case_study.md
│   └── summary.md
│
├── analysis.ipynb
├── Data_Dictionary.md
└── README.md
```