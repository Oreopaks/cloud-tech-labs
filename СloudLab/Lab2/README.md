# Отчет по лабораторной работе №2  
**Сравнение сервисов Amazon Web Services и Microsoft Azure. Создание единой кросс-провайдерной сервисной модели.**

---

## 1. Цель работы

Получение навыков аналитики и понимания спектра публичных облачных сервисов без привязки к вендору. Формирование комплексного видения облака через создание единой модели классификации, позволяющей сопоставлять и сравнивать услуги разных провайдеров (AWS и Azure) на основе их функционального назначения.

---

## 2. Исходные данные

Для выполнения работы использовались:
1.  **Готовая сервисная модель из ЛР №1** для Amazon Web Services (AWS).
2.  **Слепок данных биллинга Microsoft Azure** в формате CSV, содержащий поля: `Meter Category`, `Meter Sub-Category`, `Meter Name`, `Consumed Service`. Всего для анализа было предоставлено **42 строки** данных.

---

## 3. Ход работы

### 3.1. Методология и алгоритм работы

Была применена строгая методология, основанная на принципах, разработанных в первой лабораторной работе:

1.  **Импорт и подготовка данных**: Файл CSV с данными Azure был импортирован в табличный процессор.
2.  **Применение единой иерархии**: Классификация проводилась по пятиуровневой модели, идентичной модели из ЛР №1:
    *   **IT Tower** → **Service Family** → **Service Type** → **Service Sub Type** → **Service Usage Type**.
3.  **Кросс-провайдерное сопоставление**: Для каждого сервиса Azure определялся его **логический аналог** в AWS по сути предоставляемой услуги. Значения для колонок **IT Tower** и **Service Family** брались **точно такие же**, как и у аналога в AWS.
4.  **Детализация**: На основе анализа технических полей данных Azure (`Meter Name`) заполнялись колонки **Service Sub Type** и **Service Usage Type**.

### 3.2. Классификация услуг Microsoft Azure

В результате классификации все услуги Azure из предоставленного среза данных были распределены по следующим категориям:

| IT Tower | Service Family | Кол-во строк | Доля | Ключевые сервисы Azure (Service Type) |
| :--- | :--- | :--- | :--- | :--- |
| **Cloud Services** | Application Services | 10 | 23.8% | Azure Functions, Azure Scheduler, Notification Hubs |
| **Cloud Services** | Analytics | 7 | 16.7% | Power BI Embedded |
| **Cloud Services** | Security and Identity | 4 | 9.5% | Microsoft Sentinel, SQL Advanced Threat Protection |
| **Cloud Services** | Management Tools | 3 | 7.1% | Azure Backup, Azure Site Recovery |
| **Database** | Database | 10 | 23.8% | Azure SQL Database, Azure Synapse Analytics |
| **Storage** | Storage & Content Delivery | 5 | 11.9% | Azure Data Lake Storage, Azure Storage (Data Management) |
| **Networking** | Networking | 3 | 7.1% | Azure Firewall, Azure Traffic Manager |

### 3.3. Примеры сопоставления и классификации

| Суть услуги | Логический аналог в AWS | IT Tower (общий) | Service Family (общий) | Service Type (Azure) |
| :--- | :--- | :--- | :--- | :--- |
| Бессерверные функции | AWS Lambda | **Cloud Services** | **Application Services** | Azure Functions |
| Управляемая реляционная БД | Amazon RDS | **Database** | **Database** | Azure SQL Database |
| Объектное/озерное хранилище | Amazon S3 | **Storage** | **Storage&Content Delivery** | Azure Data Lake Storage |
| Сетевой брандмауэр | AWS Network Firewall | **Networking** | **Networking** | Azure Firewall |

### 3.4. Создание единой кросс-провайдерной модели

Основным результатом работы является сводная таблица, демонстрирующая соответствие сервисов AWS и Azure в рамках единой логической модели. Эта модель абстрагируется от названий вендоров и фокусируется на типе предоставляемого ресурса.

| IT Tower | Service Family | Пример сервиса AWS | Пример сервиса Azure |
| :--- | :--- | :--- | :--- |
| **Compute** | Compute | Amazon EC2, Amazon Lightsail | *В данных отсутствовал прямой аналог* |
| **Database** | Database | Amazon RDS, Amazon Neptune | Azure SQL Database, Azure Synapse |
| **Storage** | Storage & Content Delivery | Amazon S3 | Azure Data Lake Storage, Azure Storage |
| **Networking** | Networking | Amazon VPC, AWS Global Accelerator | Azure Firewall, Azure Traffic Manager |
| **Cloud Services** | Application Services | AWS Lambda, Amazon Lex | **Azure Functions**, Azure Scheduler |
| **Cloud Services** | Analytics | Amazon Athena, AWS Glue | **Power BI Embedded** |
| **Cloud Services** | Security and Identity | AWS Config, Amazon Macie | **Microsoft Sentinel** |
| **Cloud Services** | Management Tools | AWS Cost Explorer | **Azure Backup**, Azure Site Recovery |

---

## 4. Выводы

1.  **Цель достигнута**: Была успешно создана **единая кросс-провайдерная сервисная модель**. Это подтверждается тем, что для функционально идентичных сервисов (например, бессерверные функции AWS Lambda и Azure Functions) были применены абсолютно одинаковые категории верхнего уровня (`IT Tower: Cloud Services`, `Service Family: Application Services`).

2.  **Анализ различий в данных**:
    *   Предоставленный срез данных Azure был сфокусирован на **высокоуровневых, управляемых сервисах (PaaS и SaaS)**: базах данных, бессерверных вычислениях, аналитике и безопасности. Прямые аналоги IaaS-услуг AWS (таких как EC2) в данном конкретном файле отсутствовали.
    *   **AWS в ЛР1** показал более широкий спектр, включая как IaaS (Lightsail), так и PaaS/SaaS.
    *   Это различие подчеркивает важность контекста данных для анализа, но не мешает применению универсальной модели классификации.

3.  **Практическая ценность работы**:
    *   **Финансовый анализ (FinOps)**: Созданная модель является основой для консолидации счетов от разных облачных провайдеров. Теперь можно суммировать все затраты на "Базы данных" или "Сетевые услуги", независимо от вендора.
    *   **Стратегическое планирование**: Модель позволяет объективно сравнивать предложения провайдеров для миграции или выбора сервиса под конкретную задачу.
    *   **Унификация терминологии**: В рамках ИТ-отдела или компании можно перейти к обсуждению "бессерверной платформы", а не "Лямбды от AWS или Функций от Azure", что упрощает коммуникацию и архитектурные решения.

4.  **Итог**: В ходе работы был получен ключевой навык для современного cloud-специалиста — умение "видеть за брендом" и оперировать **абстрактными категориями облачных услуг**, что является обязательным условием для эффективного управления гибридной и мультиоблачной средой.