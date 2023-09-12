## Authentication
* `POST /api/login` - Log in a user
* `POST /api/signup` - Create a new user account
* `POST /api/logout` - Log out a user

## Personal Finance Tools
* `GET /api/dashboard/tools` - Retrieve the list of available personal finance tools

### Bills
* `GET /api/dashboard/tools/bills` - Retrieve a list of bills
* `POST /api/dashboard/tools/bills` - Create a new bill
* `GET /api/dashboard/tools/bills/:billId` - Retrieve a specific bill
* `PUT /api/dashboard/tools/bills/:billId` - Update a specific bill
* `DELETE /api/dashboard/tools/bills/:billId` - Delete a specific bill

### Budget
* `GET /api/dashboard/tools/budget` - Retrieve the user's budget
* `POST /api/dashboard/tools/budget/category` - Create a new budget category
* `PUT /api/dashboard/tools/budget/category/:categoryId` - Update a specific budget category
* `DELETE /api/dashboard/tools/budget/category/:categoryId` - Delete a specific budget category

### Savings Goals
* `GET /api/dashboard/tools/savings-goals` - Retrieve a list of savings goals
* `POST /api/dashboard/tools/savings-goals` - Create a new savings goal
* `GET /api/dashboard/tools/savings-goals/:goalId` - Retrieve a specific savings goal
* `PUT /api/dashboard/tools/savings-goals/:goalId` - Update a specific savings goal
* `DELETE /api/dashboard/tools/savings-goals/:goalId` - Delete a specific savings goal

### Reminders
* `GET /api/dashboard/tools/reminders` - Retrieve a list of reminders
* `POST /api/dashboard/tools/reminders` - Create a new reminder
* `GET /api/dashboard/tools/reminders/:reminderId` - Retrieve a specific reminder
* `PUT /api/dashboard/tools/reminders/:reminderId` - Update a specific reminder
* `DELETE /api/dashboard/tools/reminders/:reminderId` - Delete a specific reminder

## Security and Privacy
* `GET /api/dashboard/account` - Retrieve the user's account information
* `PUT /api/dashboard/account/password` - Change the user's password
* `PUT /api/dashboard/account/info` - Update the user's account information