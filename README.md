# Money Manager

**An offline-first personal finance and budgeting application built with Flutter.**

Money Manager is a personal project focused on making everyday money management more structured, transparent and reliable.

The goal is to build an application where users can understand their available money, manage budget categories, track expenses and monitor savings — with financial data stored locally.

> **Status:** Active development · Personal project

## Project Overview

Money Manager is designed around a ledger-based financial architecture rather than simply storing editable account balances.

The application is being developed with a focus on:

- Reliable financial calculations.
- Consistent transaction records.
- Explicit user approval for financial changes.
- Offline-first data storage.
- Maintainable application architecture.

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Application programming language |
| SQLite | Local database |
| SQL | Database schema, constraints and triggers |
| Git & GitHub | Version control and project management |

## Engineering Work Completed

### 1. Application Foundation
- Established the Flutter application structure.
- Built the dashboard and navigation system.
- Created a reusable design system and UI components.

### 2. Database Foundation
- Designed a relational SQLite database.
- Implemented database versioning and forward-only migrations.
- Introduced a ledger-based transaction model.
- Used integer paise for financial calculations.
- Implemented database-level integrity protections.

### 3. Financial Foundation
- Implemented opening balance setup.
- Implemented monthly income recording.
- Connected dashboard financial summaries to database records.
- Added repository and service layers to separate financial logic from the UI.

### 4. Category Management and Budget Allocation
- Implemented category creation and customization, including names, icons and colours.
- Added category editing, deactivation and reactivation.
- Implemented budget allocation from Unallocated balance with explicit confirmation.
- Added category balance tracking and carry-forward.
- Implemented category deletion with balance handling and audit records.
- Integrated real category balances and account activity into the dashboard.

### 5. Expense Management
- Implemented expense recording from allocated active spending categories.
- Added expense amount validation and insufficient-balance protection.
- Introduced expense review and explicit confirmation before posting.
- Integrated expense records into transaction history.
- Connected expense transactions to dashboard balances and Recent Activity.
- Preserved ledger-based financial integrity and immutable posted transactions.

### 6. Testing and Verification
- Created automated database, financial service and widget tests.
- Verified database migrations, financial calculations and transaction integrity.
- Tested rollback behaviour and data preservation.
- Passed all **74 automated tests**.
- Passed `flutter analyze` with no issues.
- Completed manual application testing of category management, allocation and expense workflows.

## Current Development

The project is being developed in milestones.

**Completed:** Application Foundation, Database and Financial Foundation, Category Management and Budget Allocation, and Expense Management.

Further financial workflows and application features will be developed in subsequent milestones.

## Development Philosophy

This project is also an ongoing learning experience in software engineering.

The development process emphasizes:

- Understanding architectural decisions.
- Protecting financial data integrity.
- Writing testable and maintainable code.
- Verifying functionality before considering a milestone complete.
- Improving the application through documented engineering decisions.

## Project Screenshots

Screenshots and application demonstrations will be added as the interface and features mature.

## About

Money Manager is an independently developed personal project built to explore practical software engineering through a real-world application.

**Built with Flutter and Dart.**