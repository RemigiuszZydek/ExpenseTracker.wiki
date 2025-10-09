### Database Model: Expense
| Column     | Type   | Notes                     |
|------------|--------|---------------------------|
| id         | int    | Primary key               |
| title      | str    | Expense title             |
| amount     | float  | Expense amount            |
| category   | str    | Expense category          |
| date       | date   | Date of expense           |
| created_at | datetime | Timestamp created automatically |


### Schemas

- `ExpenseCreate` — Data coming from  POST /expenses
- `ExpenseRead` — Data sent to user by GET /expenses

The database is automatically created when starting the FastAPI server if `expenses.db` does not exist.


