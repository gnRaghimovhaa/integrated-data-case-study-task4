# Analitik Hesabat

Bu layihədə 100 internship müraciət məlumatı analiz edilmişdir.

Analiz nəticəsində müraciətlərin 34%-nin qəbul edildiyi, 36%-nin rədd edildiyi və 30%-nin gözləmə statusunda olduğu müəyyən edilmişdir.

Orta score göstəricisi 76.53 olmuşdur. Statuslar üzrə score müqayisəsində qəbul olunan müraciətlərin orta score göstəricisi digər qruplardan bir qədər yüksək olmuşdur.

Proqram bölgüsünə görə AI Automation ən çox müraciət alan istiqamət olmuşdur (27%).

Data keyfiyyəti yoxlaması zamanı created_at sütununda 10 boş dəyər aşkar edilmişdir.

## Sintetik məlumat məhdudiyyəti

Bu analiz real istifadəçi məlumatları deyil, sintetik dataset üzərində aparılmışdır. Buna görə nəticələr yalnız nümunə analiz məqsədi daşıyır və real qəbul qərarları üçün istifadə edilə bilməz.


## SQL KPI Analizi

Əsas göstəricilər SQL sorğuları vasitəsilə hesablanmışdır:

- Total Applications: 100
- Average Score: 76.53
- Acceptance Rate: 34%
- Rejection Rate: 36%
- Pending Rate: 30%

İstifadə olunan sorğular:
`sql/kpi_queries.sql`



## Vizual Analiz

Hazırlanan qrafiklər:

- Applications Over Time — müraciətlərin zaman üzrə dəyişimi göstərilmişdir.
- Applications by Program — proqramlar üzrə müraciət sayı müqayisə edilmişdir.
- Acceptance Rate by Program — proqramlar üzrə qəbul faizi analiz edilmişdir.



## İstisna Halları

Analiz zamanı iki xüsusi hal yoxlanılmışdır:

1. Yüksək score alıb rədd edilən müraciətlər:
Score göstəricisi yüksək olan bəzi müraciətlərin REJECTED statusunda olduğu müşahidə edilmişdir.

2. Tarixi olmayan müraciətlər:
created_at sütununda 10 boş dəyər aşkar edilmişdir. Bu məlumatlar zaman analizində məhdudiyyət yarada bilər.



## Məhdudiyyətlər

Analiz nəticələri yalnız müşahidə olunan əlaqələri göstərir. Dataset sintetik olduğu üçün nəticələr qəbul qərarlarının səbəbini sübut etmir.
