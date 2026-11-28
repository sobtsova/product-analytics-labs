# Продуктовий дашборд: Acquisition, Monetization та Engagement

Це моя 3-тя лабораторна з візуалізації даних у Tableau. Зібрала дашборд, щоб на одному екрані було видно ріст реєстрацій, тижневу виручку та середню тривалість сесій.

Посилання на Tableau Public:
https://public.tableau.com/app/profile/sofiia.sobtsova/viz/AcquisitionMonetizationEngagement/sheet3?publish=yes

Пакетний файл (.twbx) лежить тут у репозиторії:
Продуктовий дашборд_ Acquisition, Monetization та Engagement.twbx

По даних: підключила registrations.csv, payments.csv, sessions.csv і country_info_dict.csv, зв'язала їх через user_id та country_code.

Чому обрала саме ці метрики:
- нові реєстрації показують, скільки людей приходить у продукт (пік у квітні 2024 - 81 236, у травні - 60 476).
- тижнева виручка показує гроші (пік $28 443 на тижні 29 квітня, далі спад до $19 500 на тижні 6 травня).
- середня тривалість сесії показує, чи люди затримуються в застосунку (у квітні падала до 29,6 хв, на початку травня трохи підросла до 31,6 хв).

Фільтри за датою, країною та додатком прив'язані до всіх аркушів (Apply to Worksheets - All Using This Data Source), у налаштуваннях публікації увімкнено Show Sheets.
