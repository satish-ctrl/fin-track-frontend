# FinTrack — Personal Finance Management System (Frontend)

The React frontend for FinTrack, a personal finance management system for tracking accounts, categories and transactions.

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)

## Overview

This is the web interface for FinTrack. A user can register, verify their email, log in, and then manage their accounts, categories and transactions from a dashboard. The app also has reports with charts, data export, settings, and screens for the AI finance features provided by the backend. It talks to the FinTrack Spring Boot backend over REST APIs and sends the JWT token with authenticated requests.

## Features / Pages

- Landing page and authentication pages — login, register, verify email, forgot password and reset password
- Dashboard with balance and spending summaries and charts (Recharts)
- Accounts page — add, edit and delete accounts
- Categories page — add, edit and delete categories
- Transactions page — add, edit, delete, filter and search transactions
- Reports page with charts and export options (CSV, Excel and PDF, using jsPDF and SheetJS/xlsx)
- AI Insights page for the backend AI features (insights, chatbot, categorization, prediction and anomaly detection)
- Settings page
- Protected routes, so private pages need a logged-in user
- Toast notifications (React Hot Toast) and Lucide icons

## Tech Stack

- React 19 with Vite 8
- React Router DOM for routing
- Axios for API calls
- Recharts for charts
- React Hot Toast, Lucide React
- jsPDF, jspdf-autotable and xlsx for report export

## Getting Started

### Prerequisites

- Node.js and npm
- The FinTrack backend running (see the backend repository below)

### Clone and install

```bash
git clone https://github.com/satish-ctrl/fin-track-frontend.git
cd fin-track-frontend
npm install
```

### Configuration

By default the app calls the backend at `http://localhost:8080/api`. To use a different backend, create a `.env` file and set:

```text
VITE_API_BASE_URL=<your-backend-api-url>
```

### Run the app

```bash
npm run dev
```

Other available scripts: `npm run build`, `npm run preview` and `npm run lint`.

## Related Repository

- Backend: [fin-track](https://github.com/satish-ctrl/fin-track)

## Author

**Satish Chand** — GitHub: https://github.com/satish-ctrl | LinkedIn: https://www.linkedin.com/in/satish-chand250 | Email: satishchand3536@gmail.com
