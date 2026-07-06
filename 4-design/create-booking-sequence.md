# Sequence diagram: createBooking

```mermaid
sequenceDiagram
    autonumber
    actor Client as Клиент
    participant App as Мобильное приложение
    participant API as Backend API
    participant Booking as Booking Service
    participant Slot as Slot/Availability Service

    Client->>App: Нажимает «Забронировать»
    App->>API: POST /bookings
    API->>Booking: createBooking(request)
    Booking->>Slot: checkAvailability(sessionSlotId)
    Slot-->>Booking: available / not available / expired

    alt Бронь создана успешно
        Booking->>Booking: reserve atomically
        Booking-->>API: 201 Created + booking
        API-->>App: 201 Created
        App-->>Client: Показать подтверждение
    else Конфликт по местам / дубль брони
        Booking-->>API: 409 Conflict
        API-->>App: 409 Conflict
        App-->>Client: Показать, что место уже занято
    else Слот уже недоступен или истёк
        Booking-->>API: 410 Gone
        API-->>App: 410 Gone
        App-->>Client: Показать, что слот больше недоступен
    end
```

## Смысл веток

- **201 Created** — бронь успешно создана атомарно.
- **409 Conflict** — попытка занять уже занятое место или создать дублирующую бронь.
- **410 Gone** — слот уже недоступен: отменён, закрыт или истёк по времени.
