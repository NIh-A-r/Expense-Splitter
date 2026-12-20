# Expense Splitter

A full-stack expense management application designed to simplify shared expenses among friends, hostel roommates, trips, clubs and other groups.

The application allows users to create groups, record shared expenses, split bills using different methods, track individual balances and settle debts with the minimum number of transactions.

# Technology Stack

- **Frontend:** React (JavaScript)
- **Backend:** Python, FastAPI
- **Database:** MySQL
- **ORM:** SQLAlchemy
- **Data Validation:** Pydantic
- **API Testing:** Postman
- **Version Control:** Git and GitHub

# Features

# 1. Core Features

- User registration and authentication.
- Group creation and member management.
- Add, edit and delete expenses.
- Equal expense splitting.
- Exact amount-based splitting.
- Percentage-based splitting.
- Automatic calculation of individual balances.
- Debt simplification to minimise the number of settlement transactions.
- Record and track settlements.

# 2. Advanced Features

- Multiple payers for a single expense.
- Expense categorisation (food, travel, groceries, rent, etc.).
- Receipt uploads and expense history.
- Spending analytics and visual reports.
- Recurring expenses.
- Group roles and permissions.
- Notifications for new expenses and settlements.

# 3. Additional Functionalities

- Item-wise bill splitting for shared food orders.
- UPI payment link generation for settlements.
- Automated settlement reminders.
- Group spending limits and budget tracking.
- Expense activity timeline for transparency and tracking changes.

# Database Design

The initial database design will include the following entities:

- Users
- Groups
- Group Members
- Expenses
- Expense Splits
- Settlements
- Expense Categories
- Notifications

The database will use relational constraints and appropriate relationships to maintain data consistency.

All monetary values will be stored as integer paise to avoid floating-point rounding errors.

# Development Roadmap

**Phase 1 – Foundation**

- Project setup.
- Database schema design.
- User authentication.
- Group creation and member management.

**Phase 2 – Expense Management**

- Expense creation, editing and deletion.
- Equal, exact and percentage-based splitting.
- Multiple payers.
- Expense history.

**Phase 3 – Balance and Settlement**

- Automatic balance calculation.
- Debt simplification algorithm.
- Settlement recording and tracking.

**Phase 4 – Advanced Features**

- Receipt scanning.
- Expense categorisation.
- Spending analytics.
- Recurring expenses.
- Notifications and reminders.
- Group budgets.
- Item-wise bill splitting.

**Phase 5 – Frontend Integration**

- Responsive React interface.
- Backend API integration.
- User-friendly dashboards.

**Phase 6 – Testing and Deployment**

- API testing.
- Database validation.
- Edge-case handling.
- Deployment and documentation.

# Project Goals

- Build a reliable and scalable expense management application.
- Maintain data consistency through proper database design.
- Develop modular and maintainable backend architecture.
- Provide an intuitive user experience.
- Implement efficient expense splitting and settlement algorithms.

