# S3. Бронь скасовано через 15 хвилин без оплати

```mermaid
sequenceDiagram
    autonumber
    participant TIMER as Таймер
    participant TS as TicketService
    participant PUR as PurchaseService

    TIMER->>+TS: checkReservation(purchaseId)
    TS->>+PUR: getPaymentStatus(purchaseId)
    PUR-->>-TS: status = «очікує оплати»

    alt оплату не отримано
        loop для кожного квитка покупки
            TS->>TS: setTicketStatus(«скасований»)
        end
        TS->>+PUR: cancelPurchase(purchaseId)
        PUR->>PUR: setStatus(«скасовано»)
        PUR-->>-TS: ok
        Note over TS: місце вільне — немає активного квитка (REQ-05)
    else покупку вже оплачено
        Note over TS: нічого не змінюється
    end

    TS-->>-TIMER: done
```
