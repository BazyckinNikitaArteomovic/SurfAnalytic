# ER-модель и сущности системы

## 1. Источник модели

Модель собрана по [описанию домена](../1-elicitation/domain-description.md) и [функциональным требованиям](../2-requirements/functional-requirements.md).

## 2. Границы данных

- **Read-only** — сущности, которые приложение только читает и получает из бэкенда как источник истины.
- **Read/write** — сущности, которые пользовательское приложение создаёт, изменяет или инициирует через API.

## 3. ER-модель

```mermaid
erDiagram
    CUSTOMER ||--o{ BOOKING : makes
    SESSION_SLOT ||--o{ BOOKING : contains
    SESSION_SLOT }o--|| TRACK_CONFIGURATION : uses
    SESSION_SLOT }o--|| INSTRUCTOR : assigned_to
    BOOKING ||--o| EQUIPMENT_RENTAL : includes
    BOOKING ||--o| BOOKING_RATING : receives
    BOOKING ||--o| BOOKING_CANCELLATION_REASON : may_have
    EQUIPMENT_ITEM ||--o{ EQUIPMENT_RENTAL : rented_as

    CUSTOMER {
        uuid id PK
        string name
        string phone
        string email
        string status
        datetime created_at
    }

    SESSION_SLOT {
        uuid id PK
        datetime starts_at
        datetime ends_at
        string track_type
        int capacity
        string status
        uuid instructor_id FK
    }

    TRACK_CONFIGURATION {
        uuid id PK
        string name
        string difficulty
        int max_participants
        bool speed_limited_karts
    }

    INSTRUCTOR {
        uuid id PK
        string name
        string rating_label
        string status
    }

    BOOKING {
        uuid id PK
        uuid customer_id FK
        uuid session_slot_id FK
        string status
        datetime created_at
        datetime cancelled_at
        string cancellation_source
    }

    EQUIPMENT_RENTAL {
        uuid id PK
        uuid booking_id FK
        uuid equipment_item_id FK
        int quantity
    }

    EQUIPMENT_ITEM {
        uuid id PK
        string name
        string category
        bool is_available
    }

    BOOKING_RATING {
        uuid id PK
        uuid booking_id FK
        int score
        string comment
        datetime created_at
    }

    BOOKING_CANCELLATION_REASON {
        uuid id PK
        uuid booking_id FK
        string reason_code
        string reason_text
    }
```

## 4. Описание сущностей

### Customer — Клиент

**Назначение:** профиль клиента, который делает бронирования и получает уведомления.

**Поля:**
- `id` — идентификатор клиента
- `name` — имя
- `phone` — телефон
- `email` — email, если используется в домене
- `status` — состояние учётной записи
- `created_at` — дата создания

**Источник:** бэкенд.

**Доступ в приложении:** read/write для профиля клиента, read-only для отображения имени в брони и статусе аккаунта.

### SessionSlot — Слот заезда

**Назначение:** конкретный групповой заезд с временем старта, ёмкостью и назначенным маршалом.

**Поля:**
- `id` — идентификатор слота
- `starts_at`, `ends_at` — границы заезда
- `track_type` — конфигурация трассы
- `capacity` — количество доступных мест
- `status` — состояние слота
- `instructor_id` — назначенный маршал

**Источник:** бэкенд.

**Доступ в приложении:** read-only.

### TrackConfiguration — Конфигурация трассы

**Назначение:** справочник конфигураций трассы и ограничений.

**Поля:**
- `id` — идентификатор
- `name` — название
- `difficulty` — уровень сложности
- `max_participants` — максимальное число участников
- `speed_limited_karts` — есть ли ограничение скорости для части картов

**Источник:** бэкенд.

**Доступ в приложении:** read-only.

### Instructor — Маршал-инструктор

**Назначение:** сотрудник, отвечающий за конкретный заезд.

**Поля:**
- `id` — идентификатор
- `name` — имя
- `rating_label` — визуальный рейтинг или бейдж
- `status` — доступность/активность

**Источник:** бэкенд.

**Доступ в приложении:** read-only.

### Booking — Бронирование

**Назначение:** запись клиента на слот.

**Поля:**
- `id` — идентификатор брони
- `customer_id` — ссылка на клиента
- `session_slot_id` — ссылка на слот
- `status` — состояние брони
- `created_at` — когда создана
- `cancelled_at` — когда отменена, если отменена
- `cancellation_source` — кто отменил: клиент или центр

**Источник:** создаётся и изменяется через API клиентского приложения.

**Доступ в приложении:** read/write.

### EquipmentRental — Прокат экипировки в брони

**Назначение:** выбранные позиции проката для конкретной брони.

**Поля:**
- `id` — идентификатор
- `booking_id` — ссылка на бронь
- `equipment_item_id` — ссылка на позицию экипировки
- `quantity` — количество

**Источник:** создаётся и изменяется через API.

**Доступ в приложении:** read/write.

### EquipmentItem — Позиция экипировки

**Назначение:** справочник доступных товаров проката.

**Поля:**
- `id` — идентификатор
- `name` — наименование
- `category` — категория товара
- `is_available` — доступность

**Источник:** бэкенд.

**Доступ в приложении:** read-only.

### BookingRating — Оценка маршала

**Назначение:** обратная связь после заезда.

**Поля:**
- `id` — идентификатор
- `booking_id` — ссылка на бронь
- `score` — оценка
- `comment` — комментарий
- `created_at` — время создания

**Источник:** создаётся приложением после заезда.

**Доступ в приложении:** write, чтение только для отображения истории при необходимости.

### BookingCancellationReason — Причина отмены

**Назначение:** текст и код причины, по которой слот или бронь были отменены центром.

**Поля:**
- `id` — идентификатор
- `booking_id` — ссылка на бронь
- `reason_code` — код причины
- `reason_text` — человекочитаемое описание

**Источник:** бэкенд.

**Доступ в приложении:** read-only.

## 5. Краткая матрица доступа

| Сущность | Доступ | Комментарий |
|----------|--------|-------------|
| Customer | read/write | Профиль клиента редактируется в приложении |
| SessionSlot | read-only | Расписание приходит из API |
| TrackConfiguration | read-only | Справочник конфигураций трассы |
| Instructor | read-only | Маршал показывается только для просмотра |
| Booking | read/write | Создание, отмена, просмотр статуса |
| EquipmentRental | read/write | Выбор экипировки в составе брони |
| EquipmentItem | read-only | Каталог проката приходит из API |
| BookingRating | write | Оценка создаётся клиентом после заезда |
| BookingCancellationReason | read-only | Причина отмены приходит из API |
