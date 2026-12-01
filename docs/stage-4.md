# Этап 4. Физическое проектирование (PostgreSQL) — стоматологическая клиника

**Вход** — [логическая схема этапа 3](stage-3.md) из 8 таблиц и [требования этапа 1](stage-1.md). Типы и индексы подобраны для поиска свободного времени, просмотра приёмов, выставления счетов и учёта материалов.

## 1. Физическая схема БД

### Пациент (`patient`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `full_name` | `TEXT` | NOT NULL |
| `phone` | `TEXT` | NOT NULL |
| `birth_date` | `DATE` | NULL |

**Индексы.** PK для поиска профиля по ID.

### Врач (`doctor`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `full_name` | `TEXT` | NOT NULL |
| `specialization` | `TEXT` | NOT NULL |

**Индексы.** PK для выбора врача по ID. Список из 5 врачей читается последовательным сканированием.

### Рабочее расписание (`work_schedule`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `doctor_id` | `BIGINT` | NOT NULL, FK → `doctor(id)` |
| `starts_at` | `TIMESTAMPTZ` | NOT NULL |
| `ends_at` | `TIMESTAMPTZ` | NOT NULL, `CHECK (ends_at > starts_at)` |

**Индексы.** `EXCLUDE USING GiST` по `doctor_id WITH =` и диапазону `tstzrange(starts_at, ends_at, '[)') WITH &&` предотвращает пересечения рабочих интервалов врача (Б3).

### Приём (`appointment`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `patient_id` | `BIGINT` | NOT NULL, FK → `patient(id)` |
| `doctor_id` | `BIGINT` | NOT NULL, FK → `doctor(id)` |
| `starts_at` | `TIMESTAMPTZ` | NOT NULL |
| `ends_at` | `TIMESTAMPTZ` | NOT NULL, `CHECK (ends_at > starts_at)` |
| `status` | `TEXT` | NOT NULL, `DEFAULT 'запланирован'`, `CHECK (status IN ('запланирован', 'завершён', 'отменён'))` |
| `conclusion` | `TEXT` | NULL |

**Индексы.** B-tree по `(patient_id, starts_at DESC)` и `(doctor_id, starts_at)` для списков приёмов. Два ограничения `EXCLUDE USING GiST` проверяют пересечение диапазонов по `doctor_id` и `patient_id` соответственно. Оба используют тот же диапазон `[)` и предикат `WHERE (status <> 'отменён')` (Б2).

### Счёт (`invoice`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `appointment_id` | `BIGINT` | NOT NULL, UNIQUE, FK → `appointment(id)` |
| `issued_on` | `DATE` | NOT NULL |
| `amount` | `NUMERIC(12,2)` | NOT NULL, `CHECK (amount >= 0)` |
| `payment_status` | `TEXT` | NOT NULL, `DEFAULT 'не оплачен'`, `CHECK (payment_status IN ('не оплачен', 'оплачен'))` |

**Индексы.** `UNIQUE (appointment_id)` создаёт B-tree для поиска счёта по приёму и ограничивает число счетов одним на приём (Б7).

### Статус (`procedure_record`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `appointment_id` | `BIGINT` | NOT NULL, FK → `appointment(id)` |
| `procedure_name` | `TEXT` | NOT NULL |
| `quantity` | `INTEGER` | NOT NULL, `CHECK (quantity > 0)` |
| `unit_price` | `NUMERIC(12,2)` | NOT NULL, `CHECK (unit_price >= 0)` |
| `performed_at` | `TIMESTAMPTZ` | NULL до выполнения |
| `note` | `TEXT` | NULL |

**Индексы.** B-tree по `(appointment_id)` для списка процедур и расчёта счёта.

### Материал (`material_batch`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `name` | `TEXT` | NOT NULL |
| `unit` | `TEXT` | NOT NULL |
| `batch_number` | `TEXT` | NOT NULL |
| `supplier` | `TEXT` | NOT NULL |
| `delivered_on` | `DATE` | NOT NULL |
| `manufactured_on` | `DATE` | NULL, `CHECK (manufactured_on <= delivered_on)` |
| `expires_on` | `DATE` | NOT NULL, `CHECK (delivered_on <= expires_on)` |
| `received_quantity` | `NUMERIC(14,3)` | NOT NULL, `CHECK (received_quantity > 0)` |
| `stock` | `NUMERIC(14,3)` | NOT NULL, `CHECK (stock BETWEEN 0 AND received_quantity)` |
| `purchase_unit_price` | `NUMERIC(12,2)` | NOT NULL, `CHECK (purchase_unit_price >= 0)` |

**Индексы.** PK для чтения и обновления выбранной партии. Для сводки по всем остаткам достаточно сканирования около 2 600 строк за пять лет.

### Расход материала (`material_usage`)

| Колонка | Тип PostgreSQL | Ограничения |
| --- | --- | --- |
| `id` | `BIGINT` | PK, IDENTITY |
| `procedure_record_id` | `BIGINT` | NOT NULL, FK → `procedure_record(id)` |
| `material_batch_id` | `BIGINT` | NOT NULL, FK → `material_batch(id)` |
| `quantity` | `NUMERIC(14,3)` | NOT NULL, `CHECK (quantity > 0)` |
| `used_at` | `TIMESTAMPTZ` | NOT NULL |

**Индексы.** B-tree по `(procedure_record_id)` для просмотра расхода по процедуре и `(material_batch_id)` для истории партии и сверки остатка.

### Проверки и транзакции

- CHECK из таблиц задают неотрицательные цены и суммы (Б4) и положительные количества (Б5). Для каждой колонки `NUMERIC` добавляется `CHECK (колонка <> 'NaN'::numeric)`, поскольку PostgreSQL считает `NaN` больше любого обычного числа.
- Для диапазонов подключается `btree_gist`. Границы `[)` разрешают соседние приёмы. При записи и переносе проверяются будущее время и вхождение в рабочий интервал, при правке расписания — покрытие записанных приёмов. Проверки проходят в одной транзакции с изменением под блокировкой строки врача (Б2, Б3).
- При поступлении `stock = received_quantity`. Списания и изменение остатков выполняются в одной транзакции с блокировкой затронутых партий. Проверяются время выполнения процедуры и даты использования партии в часовом поясе клиники (Б6).
- Запись процедур и расхода, завершение и выставление счёта используют блокировку строки приёма. При выставлении проверяется статус «завершён», затем в `invoice` записывается сумма `SUM(quantity * unit_price)` выполненных процедур, для пустого списка — 0. При оплате обновляется `invoice.payment_status`. Цена выполненной процедуры и история завершённого приёма защищаются проверками в транзакции (Б7). Доступ к данным проверяет приложение (Б1).

## 2. Обоснование выбора типов и индексов

### Типы

| Решение | Обоснование |
| --- | --- |
| `BIGINT IDENTITY` для PK, `BIGINT` для FK | PostgreSQL назначает ID, а типы PK и FK совпадают. |
| `NUMERIC(12,2)` для цен и сумм | Точная десятичная арифметика, две цифры для копеек. |
| `INTEGER` для процедур, `NUMERIC(14,3)` для материалов | Процедуры считаются поштучно. Для материалов предусмотрены доли единицы с точностью до 0,001. |
| `TIMESTAMPTZ` и `DATE` | Время приёмов, процедур и расхода хранится как момент. Дата рождения, день выставления счёта и даты партии хранятся как календарные даты. |
| `TEXT` и `CHECK` | Телефон и номер партии сохраняют символы и ведущие нули. Допустимые статусы явно заданы ограничениями. |

### Индексы

| Запрос из ТЗ | Индекс | Эффект | Цена |
| --- | --- | --- | --- |
| Свободное время, запись и перенос (П1, П2) | GiST по врачу в `work_schedule` и `appointment`, GiST по пациенту в `appointment` | Поиск интервалов по пересечению и проверка конфликтов при записи. | Поддержка GiST при изменении интервалов и статуса. |
| Приёмы и счета пациента, расписание врача (П3) | `appointment(patient_id, starts_at DESC)`, `appointment(doctor_id, starts_at)`, `invoice(appointment_id)` | Приёмы отбираются по человеку и времени, счёт присоединяется по ID приёма при наличии. | Два B-tree для приёмов и один для счёта. |
| Расход и остаток партии (П4) | PK в `material_batch`, два B-tree по FK в `material_usage` | Доступ к остатку по ID, поиск списаний по процедуре и партии. | Два B-tree на запись расхода. |
| Расчёт счёта (П5) | `procedure_record(appointment_id)` | Выборка процедур одного приёма перед суммированием. | Один B-tree на запись процедуры. |

## 3. Стратегии хранения

- **Партиционирование.** Стартовая схема без партиций. По оценке этапа 1 за пять лет будет 37 500 приёмов и 150 000 списаний. При росте `material_usage` до порядка 10 млн строк проверить годовые `RANGE`-партиции по `used_at` на отчётах за период. Для такого варианта потребуется включить `used_at` в PK.
- **Табличные пространства.** Таблицы, индексы и WAL размещаются на одном SSD, таблицы и индексы используют табличное пространство по умолчанию.
- **Fillfactor.** Для `material_batch` выбран `fillfactor = 90`, чтобы освободить место на странице для HOT-обновлений неиндексируемого `stock`. У остальных таблиц настройки по умолчанию.
- **Сжатие и надёжность.** Длинные заключения и примечания обрабатывает стандартный TOAST. WAL и стандартная долговечность транзакций сохраняются.

## 4. Использование особенностей СУБД

| Средство | Решение | Обоснование |
| --- | --- | --- |
| `IDENTITY` | Применено | Генерация ID для всех восьми таблиц. |
| `tstzrange`, `EXCLUDE`, `btree_gist` | Применены | Контроль пересечений по врачу и пациенту, в том числе при параллельной записи. |
| Составные B-tree | Применены | Фильтрация по ID врача или пациента с порядком по времени. |
| `NUMERIC` | Применён | Точные цены, суммы и дробные количества материалов. |
| `ENUM` | Отклонён | Списки статусов заданы через `TEXT` и `CHECK`. |
| JSONB и массивы | Отклонены | У записей фиксированные колонки. Процедуры и расходы хранятся в связанных таблицах. |

## Итог по этапу 4

Описаны 8 таблиц PostgreSQL и 9 индексов сверх PK, включая 6 B-tree и 3 GiST. Пересечения контролирует БД. Для текущих объёмов выбрано хранение на одном SSD без партиционирования.
