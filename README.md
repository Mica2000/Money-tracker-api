## Money Tracker Backend API

A Laravel-based RESTful API for managing users, wallets, and financial transactions.

This backend allows:

1. Creating users
2. Creating multiple wallets per user
3. Adding income and expense transactions
4. Automatic wallet balance calculation
5. Aggregated total balance per user

## Tech Stack
- PHP 8+
- Laravel 12
- MySQL
- REST API Architecture

## Example API Walkthrough
1. Create User - POST /api/users

![Create User](../money-tracker/resources/screenshots/create-user.png.png)

2. Create Wallet - POST /api/wallets

![Create Wallet](../money-tracker/resources/screenshots/Create-wallet.png.png)

3. Add Income - POST /api/transactions

![Add Income](../money-tracker/resources/screenshots/add-income.png.png)

4. Add Expense - POST /api/transactions

![Add Expense](../money-tracker/resources/screenshots/add-expense.png.png)

5. View User Profile & Balances - /api/users/2

![View User Profile](../money-tracker/resources/screenshots/get-user-profile.png.png)


## Available API Endpoints

- POST /api/users
- POST /api/wallets
- POST /api/transactions
- GET /api/users/{id}
- GET /api/wallets/{id}
