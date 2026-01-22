## Expenses Page — Financial Overview (Top Cards)

- GET /expenses/overview
  - Returns:
    - totalBalance
    - totalIncome
    - totalExpenses
  - Optional Query:
    - from, to (or period=day|week|month|year)

---

## Expenses Page — Categories Breakdown (Left List)

- GET /expenses/categories/breakdown
  - Returns list of categories with:
    - totalAmount per category
    - percentage per category (for progress bars)
  - Query:
    - from, to
    - period=day|week|month|year

---

## Expenses Page — Chart (Right Donut)

- GET /expenses/charts/donut
  - Returns donut segments (category distribution) for selected period
  - Query:
    - period=day|week|month|year
    - month (optional when period=month)
    - from, to (optional custom range)

---

## Categories (Dropdowns)

- GET /categories?type=expense
  - Returns expense categories (Food, Transport, Entertainment, Health, Housing, Others) and the percentages.

---

## Add New Expense

- POST /expenses
  - provides the expense details 