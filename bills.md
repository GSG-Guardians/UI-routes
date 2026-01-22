# Bills Routes

GET /api/v1/bills
- List bills. Fetches the list of bills.
- Query Params: `?type=individual`, `?type=group`, `?page=1&limit=10`
- Returns: List including bill status, date, and amounts

GET /api/v1/bills/:id
- Get bill details. Includes participants for group bills.
- Returns: Full details of the specific bill

POST /api/v1/bills
- Create a new bill record.
- Body: `{ "name": "string", "amount": 100, "date": "ISO-8601", "type": "individual | group" }`

PUT /api/v1/bills/:id
- Update bill name, amount, or settings.
- Body: updated fields

DELETE /api/v1/bills/:id
- Delete a bill record.

PATCH /api/v1/bills/:id/status
- Update payment status (paid / unpaid).
- Body: `{ "status": "paid" }` or `{ "status": "unpaid" }`

GET /api/v1/users/search
- Search users to add participants for group bills.
- Query Params: `?name=john`

POST /api/v1/bills/smart-parse
- Smart Bill (AI). Auto-fills form from image, PDF, or text.
- Body: Image / PDF file or text blob
- Returns: Parsed data to auto-fill the form
