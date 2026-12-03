# S1. Успішна покупка з двома знижками

```mermaid
sequenceDiagram
    autonumber
    actor V as Глядач
    participant UI as Сайт
    participant TS as TicketService
    participant TIMER as Таймер
    participant PS as PricingService
    participant PUR as PurchaseService
    participant PAY as Платіжна система
    participant MAIL as Поштовий сервіс

    V->>+UI: selectSeat(sessionId, row=5, seat=12)
    UI->>+TS: reserveSeat(sessionId, seatId)
    TS->>TS: checkSeatAvailable()
    TS->>TIMER: startTimer(ticketId, 15 хв)
    TS-->>-UI: ticket (status = «заброньований»)

    UI->>+PS: calculatePrice(ticketId, viewerId)
    Note over PS: ціна категорії «звичайне» — 200 грн
    opt статус студента підтверджено
        PS->>PS: applyStudentDiscount(10%)
    end
    PS->>+TS: hasAttendedTicket(viewerId)
    TS-->>-PS: false
    opt немає квитків з відміткою відвідування
        PS->>PS: applyFirstFilmDiscount(20%)
    end
    PS-->>-UI: price = 140 грн

    UI->>+PUR: createPurchase(ticketIds, total=140)
    PUR-->>-UI: purchaseId (status = «очікує оплати»)
    UI-->>-V: redirectToPayment(purchaseId)

    V->>+PAY: pay(purchaseId, 140 грн)
    PAY->>+PUR: paymentConfirmed(purchaseId)
    PUR->>PUR: setStatus(«оплачено»)
    PUR->>+TS: markTicketsPaid(purchaseId)
    TS-->>-PUR: ok
    PUR->>+MAIL: sendTicket(email, ticket)
    MAIL-->>-PUR: sent
    PUR-->>-PAY: ack
    PAY-->>-V: redirectToSite(purchaseId)

    V->>+UI: showResult(purchaseId)
    UI-->>-V: «Оплата успішна, квиток надіслано на пошту»
```
