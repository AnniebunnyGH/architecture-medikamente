# Задание 1. Анализ безопасности системы «Медикаменте»

## Состав решения

1. **[Аудит безопасности, список проблемных зон, матрица защиты и механизм тегирования](./security-audit-and-problems.md)**
   - Инвентаризация всех категорий конфиденциальных данных и **7 неучтённых (теневых) потоков**, выявленных при сопоставлении описания компании с C4-диаграммой As-Is.
   - Аудит безопасности и реестр **14 проблемных зон (`P-01`–`P-14`)** с привязкой к 152-ФЗ, 323-ФЗ, ФСТЭК № 21, Privacy by Design, Data Minimization и Data Lineage.
   - Реестр данных для защиты с выбором методов (**шифрование**, **обфускация/маскирование/псевдонимизация**, **обезличивание**).
   - Архитектура сквозного **механизма тегирования данных** (`OpenMetadata`, `Microsoft Presidio`, `OPA`, `VictoriaMetrics`, `Elastic SIEM`, `DLP`).
   - Сводный список инструментов и мер защиты для каждого потока данных.
2. **[Диаграммы потоков данных (DFD) — визуализация в Markdown/Mermaid](./dfd-diagrams.md)**
   - Все 6 бизнес-процессов в двух версиях: **As-Is** и **Protected (To-Be)**.
3. **Исходные диаграммы потоков данных в формате `draw.io` ([`diagrams/`](./diagrams/))** — по отдельному файлу на каждый процесс (в каждом файле 2 вкладки: `As-Is` и `Protected (To-Be)`):
   - [01-patient-registration.drawio](./diagrams/01-patient-registration.drawio) — Регистрация пациента и заключение договора.
   - [02-appointment-and-medical-records.drawio](./diagrams/02-appointment-and-medical-records.drawio) — Запись на приём и ведение медицинской карты.
   - [03-laboratory-analyses.drawio](./diagrams/03-laboratory-analyses.drawio) — Направление и получение лабораторных анализов.
   - [04-payments-and-accounting.drawio](./diagrams/04-payments-and-accounting.drawio) — Оплата медицинских услуг и бухгалтерский учёт.
   - [05-hr-payroll-and-inventory.drawio](./diagrams/05-hr-payroll-and-inventory.drawio) — Кадровый учёт, начисление зарплаты и учёт ТМЦ.
   - [06-business-analytics.drawio](./diagrams/06-business-analytics.drawio) — Бизнес-аналитика и управленческая отчётность (BI / ML / AI).
