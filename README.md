# 🏠 Rental Management System

[![CI](https://github.com/Dayende-ib/rental-management/actions/workflows/ci.yml/badge.svg)](https://github.com/Dayende-ib/rental-management/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-Riverpod-02569B?logo=flutter&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

![Preview](docs/apercu.webp)

A comprehensive solution for managing rental properties, tenants, contracts, and maintenance requests. This system consists of a backend API, a web administrative dashboard, and a mobile application for tenants.

## 📂 Project Structure

The project is organized into three main components:

- **[Backend](./backend/README.md)**: REST API built with Node.js, Express, and Supabase. Handles authentication, data persistence, and business logic.
- **[Web App](./web/README.md)**: Administrative dashboard for property managers and admins. Built with React and Vite.
- **[Mobile App](./mobile/README.md)**: Mobile application for tenants to view properties, pay rent, and request maintenance. Built with Flutter.

## 🚀 Key Features

- **Role-Based Access Control**:
  - **Admin/Manager**: Full access via the Web Dashboard.
  - **Tenants**: Limited access to their own data via the Mobile App.
  - **Public/Guest**: View available properties.
- **Property Management**: Track properties, availability, and details.
- **Tenant Management**: Manage tenant profiles and history.
- **Contract Management**: Digital contract creation, negotiation, and signing.
- **Financials**: Rent payment tracking, graphical dashboards (Web), and payment proofs (Mobile).
- **Maintenance**: Issue reporting and tracking workflow.

## 🛠️ Technology Stack

- **Backend**: Node.js, Express, Supabase (PostgreSQL + Auth + Storage).
- **Web**: React.js, Vite, TailwindCSS, Axios.
- **Mobile**: Flutter, Riverpod, Http.

## 🧭 Architecture

```mermaid
flowchart LR
    W[Web dashboard<br/>React + Vite] -- REST --> B[API<br/>Node.js + Express]
    M[Tenant mobile app<br/>Flutter] -- REST --> B
    B --> S[(Supabase<br/>PostgreSQL, Auth, Storage)]
```

## 🏁 Getting Started

To get the entire system running locally, you need to set up each component independently. Please refer to the specific README files for detailed instructions:

1. **Setup Backend**: Follow instructions in [backend/README.md](./backend/README.md).
2. **Setup Web**: Follow instructions in [web/README.md](./web/README.md).
3. **Setup Mobile**: Follow instructions in [mobile/README.md](./mobile/README.md).

## 📄 License

This project is licensed under the [MIT License](LICENSE).


