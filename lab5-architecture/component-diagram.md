# Компонентна діаграма: система кінотеатру

```mermaid
flowchart TB
    subgraph SYS["🏢 Система кінотеатру — межа системи"]
        subgraph UI["Інтерфейси користувача"]
            WEB["«component»<br/>Сайт"]
            STAFF["«component»<br/>Панель персоналу"]
        end

        iAPI(("REST API"))
        API["«component»<br/>API"]

        subgraph SVC["Сервіси"]
            SCH["«component»<br/>ScheduleService"]
            TKT["«component»<br/>TicketService"]
            PRC["«component»<br/>PricingService"]
            PUR["«component»<br/>PurchaseService"]
            ACC["«component»<br/>AccountService"]
            TMR["«component»<br/>Таймер"]
        end

        iSch(("ISchedule"))
        iRes(("IReservation"))
        iTQ(("ITicketQuery"))
        iPrc(("IPricing"))
        iPur(("IPurchase"))
        iCb(("IPaymentCallback"))
        iAcc(("IAccount"))
        iTim(("ITimer"))

        iDA(("IDataAccess"))
        DA["«component»<br/>Data Access"]
        DB[("База даних")]
    end

    PAY["«external»<br/>Платіжна система"]
    MAIL["«external»<br/>Поштовий сервіс"]
    REG["«external»<br/>Реєстр студентів"]
    iPay(("IPayment"))
    iEmail(("IEmail"))
    iReg(("IStudentRegistry"))

    %% UI → API
    API --- iAPI
    WEB -.-> iAPI
    STAFF -.-> iAPI

    %% API → сервіси
    API -.-> iSch
    API -.-> iRes
    API -.-> iPrc
    API -.-> iPur
    API -.-> iAcc

    %% надані інтерфейси сервісів
    SCH --- iSch
    TKT --- iRes
    TKT --- iTQ
    PRC --- iPrc
    PUR --- iPur
    PUR --- iCb
    ACC --- iAcc
    TMR --- iTim

    %% потреби сервісів
    TKT -.-> iSch
    TKT -.-> iTim
    PRC -.-> iTQ
    PRC -.-> iAcc
    PUR -.-> iRes
    TMR -.-> iRes
    TKT -.-> iPur
    PRC -.-> ISch

    %% зовнішні інтеграції
    PAY --- iPay
    PUR -.-> iPay
    PAY -.-> iCb
    MAIL --- iEmail
    PUR -.-> iEmail
    REG --- iReg
    ACC -.-> iReg

    %% доступ до даних
    DA --- iDA
    SCH -.-> iDA
    TKT -.-> iDA
    PRC -.-> iDA
    PUR -.-> iDA
    ACC -.-> iDA
    DA --> DB
```

**Легенда:** 
суцільна лінія до кола — компонент **надає** інтерфейс (provided);
пунктирна стрілка до кола — компонент **потребує** інтерфейс (required);
«external» — зовнішні системи поза межею.
