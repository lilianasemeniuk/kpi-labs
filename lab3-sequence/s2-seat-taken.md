# S2. Місце вже заброньоване іншим глядачем

```mermaid
sequenceDiagram
    autonumber
    actor V as Глядач
    participant UI as Сайт
    participant TS as TicketService

    V->>+UI: selectSeat(sessionId, row=5, seat=12)
    UI->>+TS: reserveSeat(sessionId, seatId)
    TS->>TS: findActiveTicket(sessionId, seatId)

    alt є квиток зі статусом «заброньований» або «оплачений»
        TS->>TS: getFreeSeats(sessionId)
        TS-->>UI: seatTaken(freeSeats)
        UI-->>V: «Місце зайняте» + вільні місця на сеанс
    else місце вільне
        TS-->>UI: ticket (status = «заброньований»)
        UI-->>V: перехід до розрахунку ціни (див. S1)
    end

    deactivate TS
    deactivate UI
```

Activation bars Сайту й TicketService починаються до фрагмента `alt` і закінчуються після нього, тобто не обриваються в жодній гілці.
