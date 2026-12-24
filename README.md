# Mall Management System (MallDB)

A desktop application for managing a shopping mall, built as a university project with C++, Qt 6 and Microsoft SQL Server.

> The source code is private. This page is a showcase of the project.

## Overview
The system gives mall staff one place to manage stores, customers, employees and salaries, with summary cards that update as the data changes. The interface combines Arabic and English with a right-to-left layout.

## Features
- Add, edit and delete stores, customers and employees
- Issue and delete salary records (base + bonus − deduction)
- Summary cards: store count, total monthly rent, employee count, total salaries
- Instant search in every table
- CSV export for store rents and salaries

## Tech Stack
| Layer | Technology |
|---|---|
| Language | C++17 |
| UI | Qt 6 (Qt Widgets) |
| Data access | Qt SQL (ODBC) |
| Database | Microsoft SQL Server |
| Build | CMake |

## Database Schema
MallDB has 11 tables. The current app screens use Stores, Customers, Employees and Salaries; the others are part of the database design.

| Area | Tables |
|---|---|
| Used by the app | Stores, Customers, Employees, Salaries |
| Leasing | Shops, ShopCategories, Tenants, RentalContracts, Payments |
| Operations | Departments, MaintenanceRequests |

```mermaid
erDiagram
    Employees ||--o{ Salaries : receives
    ShopCategories ||--o{ Shops : groups
    Shops ||--o{ RentalContracts : "leased by"
    Tenants ||--o{ RentalContracts : signs
    RentalContracts ||--o{ Payments : "paid through"
    Shops ||--o{ MaintenanceRequests : has
```

## Screenshots
_Coming soon._ Add images to the `screenshots` folder, then link them like this:

`![Stores screen](screenshots/stores.png)`

## Credits
**Team**
- Mostafa Osama Ahmed
- Yousef Emad Elsaied
- Mohamed Ibrahim Mohamed
- Mahmoud Mohamed Nady

**Supervisor:** Dr. Hesham Hamed

## License
All Rights Reserved. See [LICENSE](LICENSE).
