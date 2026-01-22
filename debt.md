# Debt Routes

GET /api/v1/debts
- List all debts for the current user.
- Query Params: `?type=loaned`, `?type=borrowed`, `?status=active|settled`, `?page=1&limit=10`
- Returns: List of debt records including person name, amount, and due date.

GET /api/v1/debts/:id
- Get full details of a specific debt.
- Returns: Debt details including transaction history and notes.

POST /api/v1/debts
- Create a new debt record.
- Body: `{ "personName": "string", "amount": 100, "type": "loaned | borrowed", "dueDate": "ISO-8601", "notes": "string" }`

PUT /api/v1/debts/:id
- Update debt details like amount, due date, or notes.
- Body: updated fields

DELETE /api/v1/debts/:id
- Delete a debt record.

PATCH /api/v1/debts/:id/settle
- Mark a debt as settled (fully paid).
- Body: `{ "settledDate": "ISO-8601" }`

GET /api/v1/debts/summary
- Get financial summary of total loaned vs borrowed amounts.
- Returns: `{ "totalLoaned": 500, "totalBorrowed": 200, "netInternal": 300 }`
