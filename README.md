I have a full-stack project. It has exactly two folders at the top level, 
named exactly:

- backend
- frontend

Inside "backend", there is already a file called package.json with these 
dependencies already installed: express, cors, better-sqlite3. Do not create 
a package.json. Do not run npm install. Just write the code file.

Inside "frontend", there is already a React + Vite project scaffolded. There 
is already a file at frontend/src/main.jsx which contains this exact line: 
  import App from './App.jsx'
and this exact line:
  import './index.css'
Do NOT generate main.jsx. Do NOT generate index.css. Do NOT generate 
package.json, vite.config.js, index.html, or any file other than the 3 
listed below.

Generate EXACTLY 3 files, and only these 3 files:

============================================================
FILE 1: backend/index.js
============================================================

At the very top of the file, add this exact comment on line 1:
  // backend/index.js

Requirements for this file:

1. Import express, cors, and better-sqlite3 using require() (not import/export 
   syntax — this is a CommonJS file, not an ES module).

2. Create an Express app. Call app.use(cors()) so the frontend (which will run 
   on a different port) is allowed to call this API. Call 
   app.use(express.json()) so JSON request bodies are parsed automatically.

3. Connect to a SQLite database file named exactly "data.db" in the same 
   folder as this file, using: const db = new Database('data.db');

4. Create a table named "expenses" if it does not already exist, using 
   db.exec() with a CREATE TABLE IF NOT EXISTS statement. The table must have 
   exactly these columns:
   - id: INTEGER, PRIMARY KEY, AUTOINCREMENT
   - title: TEXT, cannot be NULL (this is the name of the expense, e.g. "Groceries")
   - amount: REAL, cannot be NULL (a decimal number, e.g. 450.50)
   - category: TEXT, cannot be NULL (one of: "Food", "Transport", "Bills", 
     "Entertainment", "Other" — do NOT enforce this list in SQL, just document 
     it in a comment; the frontend will restrict the choices)
   - date: TEXT, cannot be NULL (stored as an ISO date string like "2026-07-06")
   - created_at: TEXT, cannot be NULL (the exact timestamp the row was 
     inserted, using new Date().toISOString())

5. Create exactly these 5 routes, in this exact order in the file:

   ROUTE A — POST /expenses
   - Purpose: add a new expense.
   - Read title, amount, category, date from req.body.
   - If title is missing OR amount is missing OR category is missing OR date 
     is missing, respond with HTTP status 400 and JSON body: 
     { "error": "title, amount, category, and date are all required" }
     Then stop (use "return" so the rest of the function does not run).
   - If amount is not a positive number (amount <= 0), respond with HTTP 
     status 400 and JSON body:
     { "error": "amount must be a positive number" }
     Then stop.
   - Otherwise, insert a new row into the expenses table. Set created_at to 
     new Date().toISOString().
   - On success, respond with HTTP status 201 and a JSON object containing 
     all the fields of the newly created row, including its new id.

   ROUTE B — GET /expenses
   - Purpose: list expenses, optionally filtered, with pagination.
   - Read these from req.query (the URL's query string):
     - page: a number, default to 1 if not provided or invalid
     - limit: a number, default to 10 if not provided or invalid
     - category: a string, optional. If provided, only return expenses where 
       category exactly equals this value. If not provided, return all 
       categories.
     - month: a string in "YYYY-MM" format, optional. If provided, only 
       return expenses where the "date" column starts with this string 
       (use SQL LIKE 'YYYY-MM%'). If not provided, return all months.
   - Calculate offset as (page - 1) * limit.
   - Run a COUNT query first (respecting the same category/month filters) to 
     get the total number of matching rows.
   - Then run a SELECT query (respecting the same filters) ordered by date 
     descending, limited to "limit" rows starting at "offset".
   - Respond with HTTP status 200 and this exact JSON shape:
     {
       "data": [ ...array of expense row objects... ],
       "page": <the page number used>,
       "limit": <the limit used>,
       "total": <total matching rows>,
       "totalPages": <Math.ceil(total / limit), minimum 1>
     }

   ROUTE C — GET /expenses/summary
   - Purpose: return total spending grouped by category, for a given month.
   - Read "month" from req.query (format "YYYY-MM"). If not provided, use the 
     current month (calculate it from new Date() in "YYYY-MM" format).
   - Run a SQL query that groups all expenses where date starts with that 
     month string, grouped by category, summing the amount column for each 
     category.
   - Respond with HTTP status 200 and this exact JSON shape:
     {
       "month": "<the month used, e.g. 2026-07>",
       "categories": [
         { "category": "Food", "total": 1200.50 },
         { "category": "Transport", "total": 300 }
         ... (only categories that have at least one expense that month)
       ],
       "grandTotal": <sum of all categories' totals added together>
     }

   ROUTE D — PUT /expenses/:id
   - Purpose: edit an existing expense.
   - Look up the expense by the id in the URL. If it does not exist, respond 
     with HTTP status 404 and JSON body: { "error": "Expense not found" }. Stop.
   - For any of title, amount, category, date that ARE present in req.body, 
     update that field. For any that are NOT present in req.body, keep the 
     existing stored value (do not overwrite with undefined or null).
   - Update the row in the database.
   - Respond with HTTP status 200 and the full updated row as JSON.

   ROUTE E — DELETE /expenses/:id
   - Purpose: delete an expense.
   - Delete the row where id matches the URL parameter.
   - Respond with HTTP status 200 and JSON body: 
     { "message": "Expense <id> deleted" } where <id> is the actual id value.

6. At the very bottom of the file, start the server listening on port 5000 
   (a fixed number, not from an environment variable), and console.log the 
   exact text: "Server running on http://localhost:5000"

7. Add a short comment directly above each route explaining in one sentence 
   what it does. Add a comment above the table creation explaining what the 
   table stores.

============================================================
FILE 2: frontend/src/App.jsx
============================================================

On line 1, add this exact comment:
  // frontend/src/App.jsx

This must be a single React functional component named exactly "App", 
exported as the default export at the bottom of the file 
(export default App;). It uses React hooks (useState, useEffect) imported 
from 'react'. It imports './App.css' at the top.

Define a constant at the top of the file: 
  const API_URL = 'http://localhost:5000';

The component must render, in this exact top-to-bottom order:

1. A page heading: <h1>💰 Expense Tracker</h1>

2. An "Add Expense" form inside a <div className="card">, containing:
   - A text input for the title. Placeholder text: "What did you spend on?"
   - A number input for the amount. Placeholder text: "Amount (₹)". This 
     input's HTML type must be "number" with step="0.01" and min="0".
   - A dropdown (<select>) for category, with exactly these 5 options in 
     this exact order: Food, Transport, Bills, Entertainment, Other.
   - A date input (<input type="date">). It should default to today's date 
     when the form first loads (calculate today's date in "YYYY-MM-DD" 
     format using JavaScript's Date object, do not hardcode a date).
   - A submit button with the text "Add Expense".
   - When submitted: prevent the default form submission behavior. Validate 
     that title is not empty and amount is greater than 0. If invalid, show 
     an error message in red text below the form with the text 
     "Please enter a title and a valid amount." and do not submit.
   - If valid, send a POST request to `${API_URL}/expenses` with a JSON body 
     containing title, amount (converted to a Number, not a string), 
     category, and date.
   - After a successful save: clear the title and amount fields back to 
     empty, but leave category and date as they were. Then re-fetch both the 
     expense list (page 1) and the summary data (see below).

3. A "Monthly Summary" section inside a separate <div className="card">, 
   containing:
   - A month picker (<input type="month">), defaulting to the current month.
   - When the month picker changes, re-fetch the summary for that month by 
     calling GET `${API_URL}/expenses/summary?month=<selected month>`.
   - Display each category's total as a horizontal bar: the bar's width 
     (as a percentage) should be proportional to that category's total 
     relative to the highest category total that month. Show the category 
     name and its total (formatted as "₹1,200.50") next to each bar.
   - Below the bars, show the grand total in bold: "Total: ₹<grandTotal>"
   - If there is no data for the selected month, show the text 
     "No expenses recorded for this month." instead of any bars.
   - While the summary is being fetched, show the text "Loading summary..." 
     instead of the bars.

4. An "All Expenses" list inside a third <div className="card">, containing:
   - A dropdown to filter by category. Options: "All Categories" (this means 
     no filter, send no category param to the API), then the same 5 
     categories as the add form. Changing this dropdown should reset to page 
     1 and re-fetch the list with that category filter applied.
   - Below the filter, a list of expenses. Each expense is a row showing: 
     the title, the category (as a small colored tag/pill — color does not 
     need to be specific, just visually distinct via a light background), 
     the amount (formatted as "₹450.50"), and the date (formatted as a 
     readable date, e.g. "Jul 6, 2026"). 
   - Each row has a "Delete" button on the right. Clicking it sends a 
     DELETE request to `${API_URL}/expenses/<id>` and then re-fetches the 
     current page of the list AND the summary (since deleting changes totals).
   - Below the list, pagination controls: a "◀ Prev" button (disabled when 
     on page 1), text showing "Page X of Y", and a "Next ▶" button (disabled 
     when on the last page). Clicking these changes the page number and 
     re-fetches.
   - While the list is being fetched, show the text "Loading expenses..." 
     instead of the list.
   - If the list is empty (and not loading), show the text 
     "No expenses found." instead of the list.

5. Use useEffect to fetch the expense list and the summary once when the 
   component first mounts (empty dependency array for the initial load, then 
   separate useEffects that re-run when page, categoryFilter, or 
   selectedMonth change).

6. Wrap every fetch() call in a try/catch block. If a fetch fails, log the 
   error to the console using console.error() but do not crash the page — 
   show the existing state (or an empty state) instead.

============================================================
FILE 3: frontend/src/App.css
============================================================

On line 1, add this exact comment:
  /* frontend/src/App.css */

Style the following, using plain CSS (no Tailwind, no CSS-in-JS, no external 
libraries):
- .card: white background, 1px solid light gray border, rounded corners 
  (8-12px), padding around 20px, margin-bottom around 20px between cards.
- The add-expense form: inputs and select stacked vertically with consistent 
  spacing (8-12px gaps), full width inputs, a visually distinct submit button 
  (solid background color, white text, rounded corners, pointer cursor).
- The category pill/tag on each expense row: small rounded pill shape, light 
  background color, small font size (0.75rem-0.8rem), padding around 
  4px 10px.
- The summary bars: each bar is a full-width light gray track with a colored 
  fill inside representing the percentage, height around 20-24px, rounded 
  corners, with the category name and amount as text either above or 
  overlaid on the bar.
- The delete button: red or red-tinted background, white text, small size, 
  rounded corners.
- The pagination controls: centered horizontally, buttons with a neutral 
  gray background, disabled buttons should visibly look grayed out/dimmed 
  (lower opacity) and show a "not-allowed" cursor.
- General page: max width around 600-700px, centered horizontally on the 
  page using margin: 0 auto, comfortable padding around the edges, a plain 
  readable font (system-ui or similar, no need to import a custom font).

============================================================
ADDITIONAL RULES THAT APPLY TO ALL 3 FILES
============================================================

- Every function must have a one-line comment above it explaining what it does.
- Do not use any external npm packages other than express, cors, and 
  better-sqlite3 in the backend, and react (already available) in the 
  frontend. Do not import any UI component library, icon library, or CSS 
  framework.
- Do not add authentication, login, or user accounts of any kind — this is a 
  single-user local app.
- Do not add TypeScript — plain JavaScript / JSX only.
- Keep every file self-contained: do not create any additional helper files, 
  utility files, or separate component files. Everything for the frontend 
  must live inside App.jsx and App.css only.
- Assume the backend will run on port 5000 and the frontend will run on a 
  different port (Vite's default), so CORS must be enabled in the backend 
  or the frontend's fetch calls will fail.
