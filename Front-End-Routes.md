
## Landing/Home Page
* `/` - Landing page with description of Budget Buddy
* `/login` - Log in page
* `/signup` - Sign up page

## Authentication
* `/dashboard` - Dashboard for authenticated users
* `/logout` - Logout functionality

## Personal Finance Tools Page
* `/dashboard/tools` - Personal finance tools page

### Bills
* `/dashboard/tools/bills` - Bills management page
* `/dashboard/tools/bills/add` - Add a new bill
* `/dashboard/tools/bills/edit/:billId` - Edit a specific bill
* `/dashboard/tools/bills/delete/:billId` - Delete a specific bill

### Budget
* `/dashboard/tools/budget` - Budget management page
* `/dashboard/tools/budget/add-category` - Add a budget category
* `/dashboard/tools/budget/edit-category/:categoryId` - Edit a budget category
* `/dashboard/tools/budget/delete-category/:categoryId` - Delete a budget category

### Savings Goals
* `/dashboard/tools/savings-goals` - Savings goals management page
* `/dashboard/tools/savings-goals/add` - Add a new savings goal
* `/dashboard/tools/savings-goals/edit/:goalId` - Edit a specific savings goal
* `/dashboard/tools/savings-goals/delete/:goalId` - Delete a specific savings goal

### Reminders
* `/dashboard/tools/reminders` - Reminders management page
* `/dashboard/tools/reminders/add` - Add a new reminder
* `/dashboard/tools/reminders/edit/:reminderId` - Edit a specific reminder
* `/dashboard/tools/reminders/delete/:reminderId` - Delete a specific reminder

## Security and Privacy
* `/dashboard/account` - Account settings page
* `/dashboard/account/change-password` - Change password page
* `/dashboard/account/update-info` - Update account information page