# Admin Routes Sheet

Base: /api/admin

---

## Dashboard

### Statistics (Cards)
- GET /dashboard/statistics
  - Returns:
    - totalUsers
    - activeUsers
    - totalDebts
    - totalIncome
    - comparisonToPrevMonth (per metric)

### Financial Snapshot (Percentages)
- GET /dashboard/charts/financial-snapshot
  - Returns percentages for:
    - expenses
    - bills
    - debts

### Feature Usage
- GET /dashboard/feature-usage
  - Returns usage percentages per feature

### Monthly Carts (Time Series)
- GET /dashboard/carts
  - Returns monthly:
    - expenses
    - debts
    - incomes

---

## Users Analytics

### Users Statistics
- GET /users/statistics
  - Returns:
    - activeUsers
    - dailyUsers
    - featureAdoption
    - avgSession

### Usage Spikes
- GET /users/spikes
  - Returns:
    - expenseUsageSpikes
    - aiUsageSpikes (patterns)

### Users Charts
- GET /users/charts
  - Returns:
    - userEngagement
    - peakHourly

### Users KPIs
- GET /users/kpis
  - Returns:
    - userActions
    - groupBills

---

## Reports

### Reports Statistics
- GET /reports/statistics
  - Returns:
    - expenses
    - bills
    - debts
    - avgTransactions

### Reports Charts
- GET /reports/chart
  - Returns monthly chart for:
    - expenses
    - bills

### Reports KPIs
- GET /reports/kpis
  - Returns:
    - expensesByCategory
    - monthlyOverview

---

## Notifications

### Marketing Emails Toggle (Admin)
- PATCH /notifications/marketing-emails
  - Body:
    - enabled: boolean

### Alerts Toggle (System)
- PATCH /notifications/alerts
  - Body:
    - enabled: boolean

---

## Profile (Admin Account Setting Tab)

### Update Admin Profile
- PATCH /profile
  - Body: any editable profile fields (name, email, username, phone, bio, etc.)

---

## Settings (Matches UI Tabs: Account Setting + User Setting)

### Account Setting (Admin’s own account)
- GET  /settings/account
  - Returns admin account info (profile fields + current settings)
- PATCH /settings/account
  - Updates admin account info (same as profile edit but under settings tab)

(Optional if you support picture upload)
- POST /settings/account/profile-picture
  - Upload/replace admin profile picture
- DELETE /settings/account/profile-picture
  - Remove admin profile picture

### User Setting (System settings applied to platform users)
- GET  /settings/users
  - Returns current platform user settings:
    - allowProfilePictures (boolean)
    - maxFreeUserResponses (number)
    - profilePictureMaxSizeKb (number)
    - allowUserSignup (boolean)
    - notifyNewAiAgents (boolean)
    - sendNotificationsToUsers (boolean)
    - defaultResponseFormat (enum: textOnly | ...)
    - defaultTheme (enum: light | dark | system)
    - allowProfileEdit (boolean)

- PATCH /settings/users
  - Updates any of the above settings (partial update)

### Account Creation Fields (Dynamic Fields Builder)
- GET    /settings/users/signup-fields
  - Returns list of signup fields (ordered)

- POST   /settings/users/signup-fields
  - Add new field

- PATCH  /settings/users/signup-fields/:fieldId
  - Edit field (title, type, description, caption, charLimit, required, hidden, order)

- DELETE /settings/users/signup-fields/:fieldId
  - Delete field

- PATCH  /settings/users/signup-fields/:fieldId/toggle-required
  - Body: required: boolean

- PATCH  /settings/users/signup-fields/:fieldId/toggle-hidden
  - Body: hidden: boolean
