# Задание 2. Проектирование целевой архитектуры «Медикаменте» (C4 + Privacy by Design)

## Состав решения

- **[c4-context-mvp.drawio](./c4-context-mvp.drawio)** — диаграмма контекста в модели **C4 (Level 1 — System Context)** для целевой архитектуры MVP + Privacy by Design: все роли, экосистема «Медикаменте» с новыми блоками Privacy by Design и аналитическим слоем, внешние системы.
- **[c4-containers-mvp.drawio](./c4-containers-mvp.drawio)** — детализированная диаграмма контейнеров в модели **C4 (Level 2 — Container Diagram)**: разнесение сервисов и БД по изолированным доменам, сквозной слой Privacy by Design и обезличенный аналитический контур (Data Lake / ClickHouse / ML).
- Ниже приведены архитектурное обоснование по **7 принципам Privacy by Design**, матрица **доменов и RBAC/ABAC** для MVP, архитектура **аналитического слоя**, дорожная карта **As-Is → MVP → To-Be** и Mermaid-версии схем для быстрого просмотра в GitHub PR.

---

## 1. Применение принципов Privacy by Design в целевой архитектуре

Вместо «залатывания дыр» после запуска новых систем механизмы защиты приватности встраиваются в архитектуру **до реализации** (предупреждение рисков):

| Принцип Privacy by Design | Новые архитектурные блоки (C4) | Как предупреждает риски |
| --- | --- | --- |
| **1. Проактивность, а не реактивность** | `API Gateway + WAF`, `OPA Policy Engine`, `CI/CD OPA Quality Gate` | Нарушения (утечка нетегированных ПДн в API/ClickHouse, обход авторизации) блокируются на этапе сборки релиза и на периметре до инцидента. |
| **2. Приватность по умолчанию (Privacy by Default)** | `CRM & PII Vault` (`patient_uuid`), `Lab Pseudonymizer` (`lab_order_uuid`), `mTLS` / `TLS 1.3` везде | Новые партнёрские интеграции по умолчанию получают **только псевдонимы**, а не ФИО/контакты; шифрование включено по умолчанию для всех каналов и БД. |
| **3. Приватность встроена в архитектуру** | Изолированные домены (`PII`, `Schedule`, `EHR`, `Billing`, `ERP/HR`), `Consent & Retention Service` | ПДн физически отделены от медкарт; согласие по 152-ФЗ и сроки хранения (TTL) являются обязательной частью модели данных, а не «галочкой в PDF». |
| **4. Полная функциональность (Positive-Sum)** | `Портал клиентов / МП`, `Аналитический слой (Data Lake + ClickHouse)` | Бизнес получает 5-кратное масштабирование, самозапись, BI и ML/LLM **без компромисса** с защитой врачебной тайны и 152-ФЗ. |
| **5. Сквозная защита на всём жизненном цикле** | `HashiCorp Vault (KMS)`, `OpenMetadata + Presidio`, `Elastic SIEM + UEBA`, `DLP` | От сбора данных до удаления по запросу пациента (криптостирание ключей в Vault + каскадная очистка по TTL) и контроля почты Exchange. |
| **6. Прозрачность и проверяемость** | `Consent Portal` (в ЛК), `Elastic SIEM (WORM Audit)`, `OpenMetadata Data Lineage` | Пациент видит и управляет своими согласиями; ИБ видит полную трассировку происхождения данных (Lineage) и неизменяемый журнал доступа. |
| **7. Ориентация на пользователя** | `Anti-BOLA/IDOR` в `API Gateway`, строгий `ABAC` | В ЛК/МП пациент технически может читать только свои анализы, заключения и договоры (`JWT.sub == patient_uuid`); лишние данные не собираются. |

---

## 2. Разделение доменов данных и модель доступа (RBAC / ABAC) для MVP

В соответствии с требованиями MVP категории данных пациентов и сотрудников разнесены по **изолированным доменам** (отдельные БД/схемы, отдельные ключи шифрования, связь через суррогатный идентификатор `patient_uuid`):

| Домен | Хранилище | Категории данных (теги) | Модель доступа (RBAC / ABAC) |
| --- | --- | --- | --- |
| **PII / CRM** | `PII Vault DB` (PG + AES-256), `Docs S3` (SSE-KMS) | `TAG:PII_BASIC` (ФИО, ДР, телефон, e-mail), `TAG:PII_EXTENDED` (адрес, работа, паспорт, договор) | **RBAC:** `reception` (создание/редактирование), `crm_service`. **ABAC:** `patient` (только свой `patient_uuid`). Врач получает только отображаемое имя/возраст через UI-прокси, без доступа к паспорту/договору. |
| **Scheduling (Расписание)** | `Schedule DB` (PG) | `TAG:INTERNAL` (`appointment_id`, `patient_uuid`, `doctor_id`, филиал, слот) | **RBAC:** `reception` (видит расписание, отправляет напоминания), `doctor` (свой график), `patient` (создание/отмена своих записей). Не содержит диагнозов и ФИО напрямую. |
| **EHR (Медицинские карты)** | `EHR DB` (PG + AES-256), `Media S3` (SSE-KMS) | `TAG:PHI_MEDICAL` (хронические болезни, анамнез, диагнозы, заключения, снимки, результаты анализов) | **ABAC (OPA):** `doctor` получает доступ **только** при наличии активного/недавнего визита с данным `patient_uuid` в `Schedule DB`; `patient` — только чтение своих данных (`JWT.sub == patient_uuid`). **Запрещено** ресепшену, кассирам, бухгалтерии, складу, аналитикам. |
| **Lab Integration** | `Lab Mapping DB` (PG + AES-256) | Связка `lab_order_uuid ↔ patient_uuid` | **RBAC:** строго системная роль `lab_integration_service`. Внешняя лаборатория видит только `lab_order_uuid` и коды анализов (Privacy by Default). |
| **Billing / Payments** | `Billing DB` (PG), `ККМ` (Payment VLAN) | `TAG:FIN_PAYMENT` (`payment_token`, `contract_id`, сумма, чеки) | **RBAC:** `cashier` (текущая смена), `bookkeeper` (реестры оплат), `patient` (свои чеки). Номера карт не хранятся (PCI DSS токенизация у эквайера). |
| **ERP / HR (1С)** | `1С:Бухгалтерия` + `1С:Торговля и склад` (PG + TDE) | `TAG:HR_EMPLOYEE` (ПДн и ЗП сотрудников), `TAG:FIN_PAYMENT`, `TAG:INTERNAL` (ТМЦ) | **RBAC:** `bookkeeper/hr` (кадры, налоги, проводки), `warehouse` (только ТМЦ и закупки). Полная изоляция от медкарт. |

---

## 3. Аналитический слой с учётом Privacy by Design

В состоянии As-Is бизнес-аналитик вручную копирует сырые Excel-файлы с ФИО и анализами на свой ПК в Jupyter. В целевой архитектуре вводится **изолированный аналитический слой с жёстким барьером обезличивания**:

1. **CDC & Anonymization Pipeline (Privacy Barrier)** — данные из операционных БД (`PII`, `Schedule`, `EHR`, `Billing`, `1С`) поступают через Debezium/Kafka в конвейер трансформации, который перед записью в аналитический контур:
   - запрашивает теги колонок из **`OpenMetadata`**;
   - **удаляет** прямые идентификаторы (`TAG:PII_BASIC`, `TAG:PII_EXTENDED`, `TAG:HR_EMPLOYEE`);
   - применяет **обобщение и `k-anonymity`** (дата рождения → возрастная группа, адрес → район/филиал);
   - прогоняет неструктурированные тексты заключений (`TAG:PHI_MEDICAL`) через **`Microsoft Presidio` (NER)** для вырезания любых случайно попавших ФИО и телефонов;
   - проходит **`OPA Gate`**: если в выходной схеме обнаружено нетегированное или необезличенное поле `PII_*`/`PHI_*`, загрузка **блокируется** с алертом в `Elastic SIEM` и `VictoriaMetrics`.
2. **Data Lake (`S3 / MinIO` + `Apache Iceberg`, SSE-KMS)** — хранит очищенные, полностью обезличенные датасеты (табличные + деидентифицированные тексты) для обучения **ML-моделей и AI/LLM**.
3. **DWH (`ClickHouse`)** — хранит быстрые агрегированные витрины (`P&L`, `ABC-анализ`, загрузка врачей и филиалов) с тегом `TAG:INTERNAL`.
4. **Controlled Analytics Workspace (`JupyterHub` + BI-портал)** — аналитики и Data Scientist работают внутри защищённого Kubernetes-контура по `RBAC` + `MFA`, при этом **DLP** и сетевые политики запрещают скачивание датасетов на локальные ноутбуки. `OpenMetadata` автоматически фиксирует сквозной **Data Lineage** от операционных БД до BI-дашбордов и ML-моделей.

---

## 4. Эволюция: As-Is → MVP (2–3 мес.) → To-Be (1 год)

| Этап | Что запускается |
| --- | --- |
| **MVP (через 2–3 месяца)** | 1) Кластер `Kubernetes` + `API Gateway/WAF` + `Keycloak (AD) + OPA` + `HashiCorp Vault`.<br>2) **Портал клиентов** (самозапись на приём) и **Портал ресепшена** (контроль записей, ручные напоминания пациенту и врачу за день).<br>3) Разделение доменов (`PII Vault`, `Schedule`, `EHR`, `Consent Service`) и введение RBAC/ABAC.<br>4) Перевод `1С` в клиент-серверный режим на `PostgreSQL + TDE` и отказ от Excel кассиров.<br>5) Запуск базового `Elastic SIEM` (аудит) и `OpenMetadata` (реестр тегов). |
| **Финальное состояние (через 1 год)** | 1) **Мобильное приложение** (полный ЛК: свои анализы, заключения, договоры с защитой Anti-BOLA).<br>2) Автоматические оповещения (**Push + Голосовой робот**) с подтверждением/отменой и уведомлением ресепшена.<br>3) Промышленная API-интеграция с **лабораторией** (и будущими партнёрами) по модели псевдонимизации (`lab_order_uuid`).<br>4) Автоматическая проверка каждого релиза в **CI/CD (`OPA`)** на работу с тегированными данными + алертинг в `VictoriaMetrics` / `Elastic` + **UEBA** (выявление нетипичных действий).<br>5) Полный **Аналитический слой** (`Data Lake` + `ClickHouse` + `JupyterHub`) для BI, ML и обучения AI/LLM. |

---

## 5. Визуализация C4-диаграмм (Mermaid)

### 5.1. C4 Level 1 — System Context (MVP & To-Be)

```mermaid
flowchart TB
    Pat["Пациент<br/>(Портал / МП)"]
    Rec["Ресепшен"]
    Doc["Врач-специалист"]
    Fin["Кассир / Бухгалтер / Склад"]
    Sec["IT / ИБ-специалист"]
    BA["Бизнес-аналитик / DS"]
    Mgmt["Руководство"]

    subgraph Medikamente["Экосистема «Медикаменте» (Kubernetes + РФ ЦОД, 152-ФЗ / 323-ФЗ)"]
        Core["Медицинская и клиентская платформа (MVP Core)<br/>Порталы/МП, CRM/PII Vault, Расписание, EHR, Платежи, Lab API"]
        PbD["Контур Privacy by Design & Governance (NEW)<br/>API GW/WAF, Keycloak+OPA, Consent, Vault KMS, OpenMetadata, DLP"]
        ERP["Модернизированный Back-Office<br/>1С:Бухгалтерия, 1С:Торговля и склад (PG+TDE), ККМ, Exchange+DLP"]
        Analytics["Аналитический слой с Privacy by Design (NEW)<br/>CDC/Anonymizer, Data Lake S3/Iceberg, ClickHouse, JupyterHub/BI"]
        SIEM["Мониторинг, аудит и алертинг<br/>Elastic SIEM (WORM + UEBA), VictoriaMetrics"]
    end

    ExtLab["Внешняя лаборатория<br/>(только lab_order_uuid)"]
    ExtPay["Банк-эквайер / ОФД<br/>(PCI DSS / 54-ФЗ)"]
    ExtNot["Push / SMS / Голосовой робот"]
    ExtGov["ФНС / СФР / Поставщики (ЭДО)"]

    Pat -->|"TLS 1.3 + JWT (свои данные)"| Core
    Rec -->|"TLS 1.3 + RBAC"| Core
    Doc -->|"TLS 1.3 + ABAC"| Core
    Fin -->|"TLS 1.3 + RBAC"| ERP
    Sec -->|"Политики, теги, KMS"| PbD
    Sec -->|"Алерты НСД и аудит"| SIEM
    BA -->|"BI / ML (без сырых ПДн)"| Analytics
    Mgmt -->|"BI-дашборды"| Analytics

    Core <-->|"IAM, ABAC, KMS, Согласия, Теги [mTLS]"| PbD
    Core -->|"Реестр оплат по contract_id [mTLS]"| ERP
    Core -->|"CDC на обезличивание [mTLS]"| Analytics
    ERP -->|"Фин./ТМЦ агрегаты [mTLS]"| Analytics
    PbD -->|"Контроль тегов и OPA Gate"| Analytics
    PbD -->|"Аудит, CI/CD метрики, DLP"| SIEM

    Core <-->|"mTLS, БЕЗ ФИО"| ExtLab
    Core <-->|"Токенизация оплат"| ExtPay
    Core <-->|"Напоминания без диагнозов"| ExtNot
    ERP -->|"Отчётность КЭП / ЭДО"| ExtGov
```

### 5.2. C4 Level 2 — Container Diagram (Privacy by Design & Analytics)

```mermaid
flowchart TB
    subgraph Edge["1. Клиенты и защищённый периметр (DMZ)"]
        Web["Портал клиентов / МП / Портал ресепшена и врача"]
        GW["API Gateway + WAF (Anti-BOLA, TLS 1.3)"]
        IAM["Keycloak (AD/LDAP) + OPA (RBAC/ABAC)"]
    end

    subgraph Core["2. Операционные домены MVP (K8s, mTLS)"]
        CRM["CRM & PII Vault Service"]
        SCH["Scheduling & Reminder Service"]
        EHR["EHR & Medical Media Service"]
        LAB["Lab Integration & Pseudonymizer"]
        DB_PII[("PII Vault DB<br/>PG AES-256 | PII_*")]
        DB_SCH[("Schedule DB<br/>PG | INTERNAL")]
        DB_EHR[("EHR DB + S3<br/>PG/MinIO | PHI_MEDICAL")]
        DB_LAB[("Lab Mapping DB<br/>lab_order_uuid <-> patient_uuid")]
    end

    subgraph Finance["3. Платежи и модернизированный Back-Office"]
        PAY["Payment Gateway & Billing"]
        KKM["ККМ (Payment VLAN)"]
        ONE_C["1С:Бухгалтерия + 1С:Склад (PG+TDE)"]
        EXCH["Exchange Mail + DLP"]
    end

    subgraph PbD["4. Сквозной слой Privacy by Design (NEW)"]
        CONS["Consent & Retention Service (152-ФЗ)"]
        KMS["HashiCorp Vault (KMS / криптостирание)"]
        CAT["OpenMetadata + Presidio + CI/CD OPA Gate"]
        SIEM["Elastic SIEM + UEBA + VictoriaMetrics"]
    end

    subgraph Analytics["5. Аналитический слой с Privacy by Design (NEW)"]
        ETL["CDC & Anonymization Pipeline<br/>k-anonymity + Presidio NER + OPA Gate"]
        LAKE[("Data Lake (S3 / Iceberg)<br/>0% ПДн | ML / LLM")]
        CH[("DWH (ClickHouse)<br/>P&L, ABC | INTERNAL")]
        BI["JupyterHub + BI Portal (RBAC + DLP)"]
    end

    Web --> GW
    GW <--> IAM
    GW --> CRM & SCH & EHR & PAY
    CRM <--> DB_PII
    SCH <--> DB_SCH
    EHR <--> DB_EHR
    EHR <--> LAB
    LAB <--> DB_LAB
    KKM --> PAY
    PAY --> ONE_C

    CRM --> CONS
    KMS -.-> DB_PII & DB_EHR
    CAT -.-> ETL & SIEM
    EXCH -.-> SIEM

    DB_SCH & DB_EHR & PAY & ONE_C -->|"CDC [mTLS]"| ETL
    ETL -->|"Обезличенные датасеты"| LAKE
    ETL -->|"Агрегаты"| CH
    LAKE & CH --> BI
```
