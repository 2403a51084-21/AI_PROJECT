# Transaction Summarizer

Modern but tiny MERN project that records expenses and shows totals per category.

## Stack & Structure

```
frontend/
  src/
    main.jsx
    App.jsx
    App.css
    components/
      TransactionForm.jsx
      SummaryTable.jsx

backend/
  server.js
  db.js
  Transaction.js
  transactionRoutes.js
```

- **Frontend:** React + Vite, minimal CSS in `App.css`, axios calls inside components.
- **Backend:** Node.js + Express + Mongoose; only the four files listed above.
- **Database:** Any MongoDB URI (local or Atlas). Set `MONGODB_URI` env var or let it default to `mongodb://localhost:27017/transaction_summarizer`.

## Prerequisites
- Node.js 18+
- MongoDB running or accessible connection string

## Run the Backend
```bash
cd backend
npm install
($env:MONGODB_URI="your-uri" in PowerShell, or export in bash)
npm run dev
```
Server listens on `http://localhost:5050` by default and automatically picks the next free port if that one is busy (watch the terminal log for the actual port). You can still force a port via `PORT=<number>`. Endpoints:
- `POST /api/transactions`
- `GET /api/summary`

## Run the Frontend
```bash
cd frontend
npm install
npm run dev
```
Visit the Vite prompt (default `http://localhost:5173`). If the backend fell back to a different port, create `frontend/.env` with `VITE_API_URL=http://localhost:<actual-port>/api`.

## Demo Flow
1. Start backend, confirm Mongo connection log.
2. Start frontend dev server.
3. Enter an amount + category in the left column and submit.
4. The right column summary table refreshes automatically, showing count + total for each category.

That’s it—clean UI, tiny codebase, easy to present.
