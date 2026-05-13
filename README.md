# ⏰ DeadlinePay

> A personal finance deadline manager for common people — track salary, bills, loans, rent, and invoices in one place.

---

## 🗂 Project Structure

```
deadlinepay/
├── backend/
│   ├── config/
│   │   └── db.js
│
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── dashboardController.js
│   │   ├── deadlineController.js
│   │   ├── incomeController.js
│   │   ├── invoiceController.js
│   │   ├── loanController.js
│   │   ├── bankController.js          ← NEW
│   │   ├── transactionController.js   ← NEW
│   │   └── budgetController.js        ← NEW
│
│   ├── middleware/
│   │   └── auth.js
│
│   ├── routes/
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   ├── deadlines.js
│   │   ├── income.js
│   │   ├── invoices.js
│   │   ├── loans.js
│   │   ├── bank.js          ← NEW
│   │   ├── transactions.js  ← NEW
│   │   └── budgets.js       ← NEW
│
│   ├── services/            ← NEW (important)
│   │   ├── csvParser.js
│   │   ├── categorizer.js
│   │   └── budgetEngine.js
│
│   ├── uploads/             ← NEW
│   │   └── bank-statements
│
│   ├── schema.sql
│   ├── server.js
│   └── package.json
│
└── frontend/
    └── src/
        ├── components/
        │   └── common/
        │       ├── Layout.jsx
        │       └── Layout.css
│
        ├── pages/
        │   ├── Dashboard.jsx
        │   ├── Deadlines.jsx
        │   ├── Income.jsx
        │   ├── Invoices.jsx
        │   ├── Loans.jsx
        │   ├── Transactions.jsx   ← NEW
        │   ├── BankImport.jsx     ← NEW
        │   ├── Budgets.jsx        ← NEW
        │   ├── Login.jsx
        │   └── Register.jsx
│
        ├── utils/
        │   ├── api.js
        │   └── helpers.js
│
        ├── App.jsx
        ├── index.css
        └── index.js
```

## 🚀 Getting Started

### 1. Database Setup
```bash
mysql -u root -p < backend/schema.sql
```

### 2. Backend
```bash
cd backend
cp .env.example .env        # Fill in your DB credentials & JWT secret
npm install
npm run dev                 # Runs on http://localhost:5000
```

### 3. Frontend
```bash
cd frontend
npm install
npm start                   # Runs on http://localhost:3000
```

---

## 🔑 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login |
| GET | /api/dashboard | Dashboard stats |
| GET/POST | /api/deadlines | List / Create deadlines |
| PATCH | /api/deadlines/:id/pay | Mark paid |
| GET/POST | /api/income | List / Add income |
| GET | /api/income/summary | Monthly summary |
| GET/POST | /api/invoices | List / Create invoices |
| PATCH | /api/invoices/:id/pay | Mark invoice paid |
| GET/POST | /api/loans | List / Add loans |
| PATCH | /api/loans/:id/pay-emi | Pay monthly EMI |

---

## 🛠 Tech Stack
- **Frontend:** React.js, React Router, Recharts, Axios, react-hot-toast
- **Backend:** Node.js, Express.js, node-cron
- **Database:** MySQL
- **Auth:** JWT + bcryptjs
