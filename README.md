expense-tracker-api/
├── server.js                    # Express server entry point
├── package.json                 # Dependencies
├── .env                         # Environment variables
├── .env.example                 # Template for env vars
├── .gitignore
├── README.md
├── frontend-api-service.js      # React fetch service (copy to your frontend)
├── ExpenseTracker_API.postman_collection.json
├── scripts/
│   └── seed.js                  # Demo data generator
├── middleware/
│   ├── auth.js                  # JWT verification
│   └── errorHandler.js          # Global error handling
├── models/
│   ├── User.js                  # User model (JSON storage)
│   └── Expense.js               # Expense model (JSON storage)
└── routes/
    ├── auth.js                  # Auth endpoints
    ├── expenses.js              # CRUD endpoints
    └── reports.js               # Report generation