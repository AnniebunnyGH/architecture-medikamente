# Диаграммы потоков данных (DFD) — As-Is и защищённое состояние (Protected)

Для каждого из 6 ключевых бизнес-процессов компании «Медикаменте» подготовлена **отдельная диаграмма потоков данных** в двух версиях:
- **As-Is** — текущее состояние потоков данных с обозначением проблемных и теневых каналов;
- **Protected (To-Be)** — доработанная диаграмма с указанием мер защиты (шифрование, псевдонимизация, обезличивание, тегирование, RBAC/ABAC, аудит) на каждом этапе потока.

> Исходные файлы в нотации **DFD (Gane & Sarson)** в формате `draw.io` (каждый файл содержит две вкладки: `As-Is` и `Protected (To-Be)`) находятся в директории [`diagrams/`](./diagrams/).

### Нотация на Mermaid-схемах

- `[...]` — внешняя сущность (**External Entity**);
- `(...)` — процесс (**Process**);
- `[(...)]` — хранилище данных (**Data Store**);
- `-->` — поток данных (**Data Flow**), `-.->` — теневой/аудитный поток.

---

## Процесс 1. Регистрация пациента и заключение договора

- Файл `draw.io`: [01-patient-registration.drawio](./diagrams/01-patient-registration.drawio)

### 1.1. As-Is

```mermaid
flowchart LR
    Patient["Пациент"]
    Admin["Администратор ресепшена"]

    subgraph Office["Локальная сеть и Windows Server 2022 (общий диск)"]
        P1("1.1 Сбор базовых ПДн и расширенной анкеты")
        P2("1.2 Регистрация в таблице")
        P3("1.3 Оформление договора и сканирование")
        P4("1.4 Сохранение файлов на диск")
        D1[("D1 | Patients.xlsx")]
        D2[("D2 | Pacients/Pacient1-FIO-BD/")]
    end

    Patient -->|"ФИО, ДР, телефон, e-mail, адрес, хрон. болезни"| P1
    Admin -->|"Ручной ввод данных"| P1
    P1 -->|"Базовые ПДн"| P2
    P2 -->|"Открытый Excel, нет RBAC/аудита"| D1
    P1 -->|"Расширенные ПДн + хрон. болезни"| P3
    P3 -->|"Бумажный договор"| Patient
    P3 -->|"Сканы PDF/JPG"| P4
    P4 -->|"Папка с ФИО+ДР в имени, открытый вид"| D2
```

### 1.2. Protected (с мерами защиты)

```mermaid
flowchart LR
    Patient["Пациент"]
    Admin["Администратор ресепшена"]

    subgraph DMZ["DMZ / API Perimeter"]
        GW("1.0 API Gateway + Keycloak<br/>TLS 1.3, WAF, MFA, RBAC")
    end

    subgraph K8S["Внутренний контур K8s (mTLS + Vault KMS + OpenMetadata)"]
        P1("1.1 CRM / Patient PII Service<br/>Выдача patient_uuid + Tag")
        P2("1.2 Consent & Retention Service<br/>Учёт согласий 152-ФЗ и TTL")
        P3("1.3 EHR Intake Service<br/>Изоляция PHI по patient_uuid")
        P4("1.4 Audit & Scrubbing Collector<br/>Маскирование ПДн в логах")

        D1[("D1 | PII Vault DB<br/>AES-256 | TAG:PII_BASIC/EXTENDED")]
        D2[("D2 | Consent DB<br/>Согласия и сроки хранения")]
        D3[("D3 | Docs S3/MinIO<br/>SSE-KMS, имя = doc_uuid + Presidio")]
        D4[("D4 | EHR DB<br/>AES-256, только UUID | TAG:PHI_MEDICAL")]
        D5[("D5 | Elastic SIEM<br/>WORM-аудит + алертинг")]
    end

    Patient -->|"ПДн + анкета + согласие [TLS 1.3]"| GW
    Admin -->|"Ввод данных [TLS 1.3 + MFA]"| GW
    GW -->|"ПДн [mTLS + RBAC:reception]"| P1
    GW -->|"Согласие [mTLS]"| P2
    P1 -->|"Хрон. болезни + patient_uuid [mTLS, БЕЗ ФИО]"| P3
    P1 -->|"Шифрованные ПДн [AES-256-GCM]"| D1
    P1 -->|"Договор doc_uuid [SSE-KMS]"| D3
    P2 -->|"Запись согласия [AES-256]"| D2
    P3 -->|"Меданкета [AES-256 + ABAC]"| D4
    P1 -.->|"Событие создания"| P4
    P3 -.->|"Событие записи PHI"| P4
    P4 -->|"Аудит без открытых ПДн [TLS]"| D5
```

---

## Процесс 2. Запись на приём и ведение медицинской карты

- Файл `draw.io`: [02-appointment-and-medical-records.drawio](./diagrams/02-appointment-and-medical-records.drawio)

### 2.1. As-Is

```mermaid
flowchart LR
    Patient["Пациент"]
    Admin["Администратор ресепшена"]
    Doctor["Врач (Специалист-медик)"]

    subgraph Office["Windows Server 2022 (общий диск + Exchange)"]
        P1("2.1 Ручная запись в журнал")
        P2("2.2 Просмотр и редактирование журнала")
        P3("2.3 Осмотр и ведение медкарты")
        P4("2.4 Пересылка заключений по почте")
        D1[("D1 | Journals/Journal-Doctor-FIO.xlsx")]
        D2[("D2 | Pacients/Pacient1-FIO-BD/*")]
        D3[("D3 | Exchange Mail Server")]
    end

    Patient -->|"Запрос записи (ФИО, контакты)"| P1
    Admin -->|"Внесение записи"| P1
    P1 -->|"Открытый Excel"| D1
    Doctor -->|"Работа с расписанием"| P2
    D1 <-->|"Доступ ко ВСЕМ журналам"| P2
    Doctor -->|"Диагнозы, заключения, снимки"| P3
    P3 <-->|"Открытые JPG/PDF, доступ к чужим картам"| D2
    P3 -.->|"Теневая пересылка вложений"| P4
    P4 -.->|"Врачебная тайна без DLP"| D3
```

### 2.2. Protected (с мерами защиты)

```mermaid
flowchart LR
    Patient["Пациент (Портал / МП)"]
    Admin["Администратор ресепшена"]
    Doctor["Врач"]

    subgraph DMZ["API Perimeter"]
        GW("2.0 API Gateway + Keycloak<br/>TLS 1.3, JWT, Anti-BOLA, MFA")
    end

    subgraph K8S["Внутренний контур K8s (mTLS + OPA ABAC + DLP)"]
        P1("2.1 Scheduling Service<br/>Только patient_uuid + doctor_id")
        P2("2.2 OPA ABAC Engine<br/>Врач привязан к визиту?")
        P3("2.3 EHR & Media Service<br/>Очистка EXIF, шифрование")
        P4("2.4 SIEM Audit & UEBA<br/>Детекция массового чтения")

        D1[("D1 | Schedule DB<br/>UUID слоты | TAG:INTERNAL")]
        D2[("D2 | EHR DB<br/>AES-256 | TAG:PHI_MEDICAL")]
        D3[("D3 | Medical Media S3/MinIO<br/>SSE-KMS, media_uuid | TAG:PHI_MEDICAL")]
        D4[("D4 | Elastic SIEM + VictoriaMetrics")]
    end

    Patient -->|"Самозапись / свои заключения [TLS 1.3 + JWT]"| GW
    Admin -->|"Управление расписанием [RBAC:reception]"| GW
    Doctor -->|"Приём и медкарта [MFA]"| GW
    GW -->|"Слот записи [mTLS, без PHI]"| P1
    P1 <-->|"Запись слота [AES-256]"| D1
    GW -->|"Запрос к карте [mTLS]"| P2
    P2 -.->|"Проверка активного визита"| D1
    P2 -->|"ABAC: ALLOW"| P3
    P3 <-->|"Медкарта [AES-256-GCM]"| D2
    P3 <-->|"Снимки/PDF без ПДн [SSE-KMS]"| D3
    P3 -.->|"Лог чтения/записи PHI"| P4
    P4 -->|"WORM-аудит + алерты НСД"| D4
```

---

## Процесс 3. Направление и получение лабораторных анализов

- Файл `draw.io`: [03-laboratory-analyses.drawio](./diagrams/03-laboratory-analyses.drawio)

### 3.1. As-Is

```mermaid
flowchart LR
    DocAdm["Врач / Ресепшен"]
    Patient["Пациент"]
    Lab["Внешняя лаборатория"]

    subgraph Office["Офисная сеть и Windows Server 2022"]
        P1("3.1 Формирование реестра и направления")
        P2("3.2 Ручная отправка / приём (Outlook, бумага)")
        P3("3.3 Ручная раскладка PDF-результатов")
        D1[("D1 | Laboratory Registry/RegistryByDate.xlsx")]
        D2[("D2 | Exchange Mail Server")]
        D3[("D3 | Pacients/Pacient1-FIO-BD/*")]
    end

    DocAdm -->|"ФИО, ДР, перечень анализов"| P1
    P1 -->|"Открытый Excel"| D1
    P1 -.->|"Полные ПДн пациента"| P2
    P2 <-.->|"Письма с вложениями"| D2
    P2 <-.->|"ТЕНЕВОЙ КАНАЛ: ФИО + анализы без API"| Lab
    D2 -.->|"PDF-результаты с ФИО"| P3
    P3 -->|"Сохранение на общий диск (риск ошибки)"| D3
    P3 -.->|"E-mail / выдача на руки без контроля"| Patient
```

### 3.2. Protected (с мерами защиты — Privacy by Default)

```mermaid
flowchart LR
    Doctor["Врач"]
    Patient["Пациент (ЛК / МП)"]
    Lab["Внешняя лаборатория (Partner API)"]

    subgraph K8S["Внутренний контур K8s"]
        P1("3.1 Lab Order & Pseudonymizer<br/>patient_uuid -> lab_order_uuid")
        P2("3.2 Result Ingestion & Validation<br/>Schema, AV, Presidio, детокенизация")
        P3("3.3 Patient Portal / Mobile API<br/>Anti-BOLA: JWT.sub == patient_uuid")
        D1[("D1 | Lab Mapping DB<br/>lab_order_uuid <-> patient_uuid | AES-256")]
        D2[("D2 | EHR & Lab Results<br/>PG + S3 SSE-KMS | TAG:PHI_MEDICAL")]
        D3[("D3 | Elastic SIEM + CI/CD OPA Gate")]
    end

    subgraph DMZ["Partner API Gateway (DMZ)"]
        PGW("3.4 Partner API Gateway<br/>mTLS, OAuth2, OPA Contract Filter")
    end

    Doctor -->|"Назначение анализов [TLS 1.3 + RBAC]"| P1
    P1 -->|"Связка UUID [Vault KMS]"| D1
    P1 -->|"Только lab_order_uuid + коды тестов [БЕЗ ФИО]"| PGW
    PGW -->|"Заявка (штрих-код) [mTLS + JWS]"| Lab
    Lab -->|"Результаты по lab_order_uuid [mTLS]"| PGW
    PGW -->|"Валидированный payload [OPA: NO_EXTRA_PII]"| P2
    P2 -.->|"Поиск patient_uuid"| D1
    P2 -->|"Шифрованные результаты [AES-256]"| D2
    D2 -->|"Только анализы владельца [ABAC]"| P3
    P3 -->|"Только СВОИ анализы [TLS 1.3 + JWT]"| Patient
    PGW -.->|"Аудит Partner API"| D3
    P3 -.->|"Аудит просмотров"| D3
```

---

## Процесс 4. Оплата медицинских услуг и бухгалтерский учёт

- Файл `draw.io`: [04-payments-and-accounting.drawio](./diagrams/04-payments-and-accounting.drawio)

### 4.1. As-Is

```mermaid
flowchart LR
    Patient["Пациент"]
    Cashier["Кассир"]
    Acc["Бухгалтер"]
    Tax["ФНС / ОФД"]

    subgraph Office["Офисная сеть и Windows Server 2022"]
        P1("4.1 Приём оплаты через ККМ")
        P2("4.2 Двойной ручной учёт в Excel")
        P3("4.3 Процессинг платежей и отчётность")
        D1[("D1 | ККМ (Фискальный накопитель)")]
        D2[("D2 | Платежные Excel кассиров (ТЕНЕВЫЕ)")]
        D3[("D3 | 1С:Бухгалтерия (.1CD файловый режим)")]
    end

    Patient -->|"Оплата услуг"| P1
    Cashier -->|"Проведение чека"| P1
    P1 -->|"Фискальные данные"| D1
    P1 -->|"Сведения о платежах [TCP/IP-OLE без шифр.]"| D3
    Cashier -.->|"Ручное дублирование"| P2
    P2 -.->|"ФИО, сумма, медуслуга (открытый Excel)"| D2
    Acc -->|"Сверка и проводки"| P3
    D3 <-->|"Проводки (нет TDE и аудита)"| P3
    P3 -->|"Налоговая отчётность"| Tax
```

### 4.2. Protected (с мерами защиты)

```mermaid
flowchart LR
    Patient["Пациент (Офлайн / Портал / МП)"]
    Cashier["Кассир"]
    Acc["Бухгалтер"]
    Acq["Банк-эквайер (PCI DSS)"]
    Tax["ФНС / ОФД"]

    subgraph Fin["Payment & Finance VLAN (mTLS + RBAC)"]
        P1("4.1 Payment Gateway Service<br/>TLS 1.3, токенизация карт")
        P2("4.2 Кассовый шлюз / ККМ<br/>Отдельный VLAN, без Excel")
        P3("4.3 Сервер 1С:Бухгалтерия<br/>Клиент-серверный режим, RBAC")
        D1[("D1 | Billing DB (PostgreSQL)<br/>payment_token, contract_id | TAG:FIN_PAYMENT")]
        D2[("D2 | БД 1С (PostgreSQL + TDE)<br/>AES-256 + шифр. бэкапы")]
        D3[("D3 | Elastic SIEM (Financial Audit)")]
    end

    Patient -->|"Онлайн-оплата [TLS 1.3]"| P1
    P1 <-->|"Авторизация / токен [PCI DSS, TLS 1.3]"| Acq
    P1 -->|"Токен + contract_id [mTLS + AES-256]"| D1
    Cashier -->|"Оплата в кассе [MFA + RBAC:cashier]"| P2
    P2 -->|"Синхронизация [mTLS]"| P1
    P2 -->|"Фискальный чек [TLS]"| Tax
    D1 -->|"Реестр оплат по contract_id [HTTPS, БЕЗ PHI]"| P3
    Acc -->|"Бухучёт [TLS + RBAC:bookkeeper]"| P3
    P3 <-->|"Проводки [TLS + TDE]"| D2
    P3 -->|"Отчётность [КЭП + КриптоПро]"| Tax
    P1 -.->|"Аудит платежей"| D3
    P3 -.->|"Аудит проводок"| D3
```

---

## Процесс 5. Кадровый учёт, начисление зарплаты и учёт ТМЦ

- Файл `draw.io`: [05-hr-payroll-and-inventory.drawio](./diagrams/05-hr-payroll-and-inventory.drawio)

### 5.1. As-Is

```mermaid
flowchart LR
    Emp["Сотрудники (35 чел.)"]
    Acc["Бухгалтер"]
    WH["Сотрудник склада"]
    Gov["ФНС / СФР / Поставщики"]

    subgraph Office["Физический сервер Windows Server 2022 (SPOF)"]
        P1("5.1 Кадровый учёт и расчёт ЗП")
        P2("5.2 Внутриплатформенный обмен 1С <-> 1С")
        P3("5.3 Учёт ТМЦ и закупок оборудования")
        D1[("D1 | 1С:Бухгалтерия (.1CD)<br/>ПДн сотрудников, СНИЛС, оклады")]
        D2[("D2 | 1С:Торговля и склад (.1CD)<br/>ТМЦ, накладные")]
    end

    Emp -->|"Паспорт, СНИЛС, ИНН, больничные"| P1
    Acc -->|"Кадры и расчёт ЗП"| P1
    P1 <-->|"Файловый режим без TDE и аудита"| D1
    D1 <-->|"Синхронизация"| P2
    P2 <-->|"Незащищённый OLE"| D2
    WH -->|"Приход/расход ТМЦ"| P3
    P3 <-->|"Файловый режим .1CD"| D2
    P1 -->|"Отчётность по кадрам и налогам"| Gov
    P3 -->|"Накладные и закупки"| Gov
```

### 5.2. Protected (с мерами защиты)

```mermaid
flowchart LR
    Emp["Сотрудники"]
    Acc["Бухгалтер / HR"]
    WH["Сотрудник склада"]
    Gov["ФНС / СФР / Поставщики"]

    subgraph ERP["Изолированный ERP/HR VLAN (Клиент-серверная 1С + PostgreSQL)"]
        P1("5.1 Сервер 1С:Бухгалтерия<br/>MFA, RBAC:hr_bookkeeper")
        P2("5.2 Интеграционный шлюз<br/>Замена OLE -> mTLS API + фильтр полей")
        P3("5.3 Сервер 1С:Торговля и склад<br/>SSO, RBAC:warehouse (без HR)")
        D1[("D1 | HR/Accounting DB (PG + TDE)<br/>TAG:HR_EMPLOYEE")]
        D2[("D2 | Inventory DB (PG + TDE)<br/>TAG:INTERNAL")]
        D3[("D3 | Elastic SIEM + DLP")]
    end

    Emp -->|"Кадровые документы [TLS 1.3]"| P1
    Acc -->|"Кадры и ЗП [MFA + RBAC]"| P1
    P1 <-->|"Шифрованные ПДн и ЗП [TLS + TDE]"| D1
    P1 <-->|"Сводные проводки без ПДн [mTLS]"| P2
    P2 <-->|"Закупки ТМЦ [mTLS]"| P3
    WH -->|"Учёт ТМЦ [TLS 1.3 + RBAC]"| P3
    P3 <-->|"ТМЦ [TLS + TDE]"| D2
    P1 -->|"Отчётность [КЭП + TLS]"| Gov
    P3 -->|"ЭДО с поставщиками [TLS]"| Gov
    P1 -.->|"Аудит HR/ЗП + DLP"| D3
    P3 -.->|"Аудит склада"| D3
```

---

## Процесс 6. Бизнес-аналитика и управленческая отчётность (BI / ML / AI)

- Файл `draw.io`: [06-business-analytics.drawio](./diagrams/06-business-analytics.drawio)

### 6.1. As-Is (теневой процесс — отсутствует на C4)

```mermaid
flowchart LR
    subgraph Server["Офисный файловый сервер"]
        D1[("D1 | Patients.xlsx & Journals/*.xlsx")]
        D2[("D2 | RegistryByDate.xlsx & Excel кассиров")]
        D3[("D3 | Выгрузки из 1С")]
    end

    subgraph LocalPC["Локальный ПК аналитика (вне контроля)"]
        P1("6.1 Ручное копирование Excel")
        P2("6.2 Обработка в Jupyter / Python")
        D4[("D4 | Локальный диск / Notebooks<br/>ТЕНЕВЫЕ копии ПДн и PHI")]
    end

    BA["Бизнес-аналитик"]
    Mgmt["Руководство"]

    D1 -.->|"Сырые ПДн"| P1
    D2 -.->|"Сырые PHI и оплаты"| P1
    D3 -.->|"Сырые фин. выгрузки"| P1
    BA -->|"Ручной отбор"| P1
    P1 -.->|"Необезличенные таблицы"| P2
    P2 <-.->|"Локальные копии без шифр. и TTL"| D4
    P2 -.->|"P&L, ABC через Outlook/Exchange"| Mgmt
```

### 6.2. Protected (с мерами защиты — Data Lake & Privacy by Design)

```mermaid
flowchart LR
    subgraph OLTP["Операционный контур (OLTP)"]
        D1[("D1 | PII & Schedule DBs")]
        D2[("D2 | EHR & Lab DBs")]
        D3[("D3 | Billing & 1С DBs")]
    end

    subgraph Privacy["Privacy & Anonymization Layer (K8s)"]
        P1("6.1 CDC / Anonymization Pipeline<br/>Удаление ПДн, k-anonymity, Presidio NER")
        P2("6.2 OpenMetadata + OPA Gate<br/>Блок сырых PII/PHI + Data Lineage")
    end

    subgraph Analytics["Аналитический контур (BI / ML / AI)"]
        D4[("D4 | Data Lake (S3 / Iceberg)<br/>Обезличенные датасеты | SSE-KMS")]
        D5[("D5 | DWH (ClickHouse)<br/>Агрегаты P&L, ABC | TAG:INTERNAL")]
        P3("6.3 JupyterHub / BI-портал / ML<br/>RBAC, DLP-запрет выгрузки, аудит")
    end

    BA["Бизнес-аналитик / Data Scientist"]
    Mgmt["Руководство"]

    D1 -->|"CDC [mTLS]"| P1
    D2 -->|"PHI на деидентификацию [mTLS]"| P1
    D3 -->|"Транзакции/ФОТ [mTLS]"| P1
    P1 <-->|"Валидация тегов + Lineage"| P2
    P1 -->|"Обезличенные данные ML/LLM [SSE-KMS]"| D4
    P1 -->|"Агрегаты [TLS, k-anonymity]"| D5
    D4 -->|"Обучение ML/AI [RBAC:ml_engineer]"| P3
    D5 -->|"Запросы P&L, ABC [RBAC:analyst]"| P3
    BA <-->|"Работа внутри контура [TLS 1.3 + MFA + DLP]"| P3
    P3 -->|"Интерактивные дашборды [TLS 1.3 + RBAC]"| Mgmt
```
