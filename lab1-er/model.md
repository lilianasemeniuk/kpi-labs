```mermaid
erDiagram
    FILM["Фільм"] {
        int id PK
        string title "назва"
        string genre "жанр"
        int duration "тривалість, хв"
        string country "країна"
        string age_rating "вікове обмеження"
    }
    HALL["Зал"] {
        int id PK
        string name "назва"
        string type "звичайний / VIP"
    }
    SEAT_CATEGORY["Категорія місця"] {
        int id PK
        string name "назва"
        decimal price "ціна"
    }
    SEAT["Місце"] {
        int id PK
        int row "ряд"
        int number "номер"
    }
    SESSION["Сеанс"] {
        int id PK
        date date "дата"
        time start_time "час початку"
    }
    VIEWER["Глядач"] {
        int id PK
        string email "пошта"
        string phone "телефон"
        string student_card_number "номер студентського, необов'язковий"
        boolean student_verified "статус студента підтверджено"
        string type "зареєстрований / гість"
    }
    PURCHASE["Покупка"] {
        int id PK
        datetime paid_at "час оплати"
        decimal total "загальна сума"
        int discount_percent "знижка, %"
        string status "очікує оплати / оплачено / скасовано"
    }
    TICKET["Квиток"] {
        int id PK
        decimal price "ціна з урахуванням знижок"
        string status "заброньований / оплачений / повернений / використаний / скасований"
        datetime reserved_at "час бронювання"
    }

    HALL ||--|{ SEAT : "має"
    SEAT_CATEGORY ||--|{ SEAT : "визначає ціну"
    FILM ||--o{ SESSION : "показується на"
    HALL ||--o{ SESSION : "проходить у"
    VIEWER ||--o{ PURCHASE : "робить"
    PURCHASE ||--|{ TICKET : "містить"
    SESSION ||--o{ TICKET : "на"
    SEAT ||--o{ TICKET : "на"
```
