# Reminders Routes

GET /api/v1/reminders
- Fetch all reminders. Populates the list on the main screen.
- Returns: Array of objects: `id`, `title`, `amount`, `due_date`, `frequency`, `is_active`

POST /api/v1/reminders
- Create a new reminder. Triggered by **Save Reminder** in modal.
- Body: `{ "title": "Water Bill", "amount": 50.00, "due_date": "2023-12-15", "frequency": "weekly" }`

GET /api/v1/reminders/:id
- Get single reminder. Used to pre-fill the edit modal.
- Returns: The full object for the specific reminder

PUT /api/v1/reminders/:id
- Update a reminder. Used when saving edits to an existing reminder.
- Body: `{ "title": "Water Bill", "amount": 50.00, "due_date": "2023-12-15", "frequency": "weekly" }`

PATCH /api/v1/reminders/:id/status
- Toggle active status. Used for the toggle switch on list items.
- Body: `{ "is_active": true }`
- Note: Alternatively used as **Mark as Paid**

DELETE /api/v1/reminders/:id
- Delete a reminder. Triggered by the Trash icon.
- Returns: `204 No Content`
