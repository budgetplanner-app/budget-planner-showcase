
<div align="center">

  <img src="./favicon.svg" width="100" alt="Budget Planner Logo" />

  # Budget Planner

  **Track your spending. Plan your budget. Build better financial habits.**

  A modern personal finance management web application.

  ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
  ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
  ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
  ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
  ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

  [![Live Application](https://img.shields.io/badge/Visit_Live_Application-E78BAE?style=for-the-badge&logo=googlechrome&logoColor=white)](https://budget.budgetplanner-app.workers.dev/)

</div>

---

## About the Project

Budget Planner is a personal finance management application designed to help users track their income, manage expenses, set monthly budgets, and understand their financial habits through interactive visualizations.

The application combines a clean and intuitive interface with user authentication and cloud-based financial data storage, allowing users to access their personal accounts from different devices.

## Key Features

| Feature | Description |
|---|---|
| Dashboard | View your overall financial status at a glance. |
| Transactions | Add, edit, delete, and track income and expenses. |
| Budget Management | Set monthly budgets and monitor spending. |
| Financial Analytics | Explore financial data through interactive charts. |
| Personalization | Customize account settings and currency preferences. |
| User Authentication | Create an account, sign in, and sign out. |
| Email Verification | Verify new accounts through email confirmation. |
| Password Recovery | Reset forgotten passwords through email. |
| Cloud Storage | Access personal financial data across devices. |
| Data Privacy | Restrict financial data access to its account owner. |

## Application Screenshots

### Dashboard

A complete overview of income, expenses, balance, and spending habits.

<img src="./screenshots/dashboard.png" width="100%" alt="Dashboard" />

### Transactions & Budget Management

Track daily transactions, set spending limits, and monitor budget alerts.

<table>
  <tr>
    <td align="center"><b>Transactions</b></td>
    <td align="center"><b>Budgets</b></td>
  </tr>
  <tr>
    <td><img src="./screenshots/transactions.png" width="100%" /></td>
    <td><img src="./screenshots/budgets.png" width="100%" /></td>
  </tr>
</table>

### Analytics & Authentication

Explore financial insights and access your personal account.

<table>
  <tr>
    <td align="center"><b>Financial Analytics</b></td>
    <td align="center"><b>Account Registration</b></td>
  </tr>
  <tr>
    <td><img src="./screenshots/analytics.png" width="100%" /></td>
    <td><img src="./screenshots/signup.png" width="100%" /></td>
  </tr>
</table>

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Routing | TanStack Router |
| Application Framework | TanStack Start |
| Data Visualization | Recharts |
| Database | PostgreSQL, Supabase |
| Authentication | Supabase Auth |
| Data Security | PostgreSQL Row-Level Security |
| Email Service | Brevo SMTP |
| Hosting | Cloudflare Workers |
| Build Tool | Vite |
| Version Control | Git, GitHub |

## Application Architecture

```mermaid
flowchart TD
    A[User] --> B[React Web Application]
    B --> C[Supabase Authentication]
    B --> D[Supabase Database]
    C --> E[Brevo Email Service]
    D --> F[Row-Level Security]
    G[Cloudflare Workers] --> B
```

## Live Application

Access Budget Planner directly from your browser:

**https://budget.budgetplanner-app.workers.dev/**

No installation is required to use the live application.

## Source Code

This repository serves as the official public showcase of Budget Planner, presenting its features, user interface, technology stack, and application architecture.

The application source code is maintained in a separate private repository managed collaboratively by both developers.

## Developers

<div align="center">

| Ecenaz Akbulut | Hümeyra Asar |
|:---:|:---:|
| <img src="https://github.com/ecenazakbulutt.png" width="90" /> | <img src="https://github.com/humeyraasar.png" width="90" /> |
| [@ecenazakbulutt](https://github.com/ecenazakbulutt) | [@humeyraasar](https://github.com/humeyraasar) |
| Co-developer | Co-developer |

</div>

---

<div align="center">

Developed by Ecenaz Akbulut & Hümeyra Asar.

**Budget Planner · 2026**

</div>
<!-- Project maintained by Ecenaz Akbulut and Hümeyra Asar -->
