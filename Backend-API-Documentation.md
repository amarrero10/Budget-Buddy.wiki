## USER AUTHENTICATION/AUTHORIZATION

### Get all users

**Description:** Returns information about all users in a dictionary.

- **Require Authentication:** No

- **Request:**
  - **Method:** GET
  - **URL:** `/users/`
  - **Body:** None

- **Successful Response when there is a logged-in user:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "users": [
        {
          "id": 1,
          "firstName": "John",
          "lastName": "Smith",
          "email": "john.smith@gmail.com",
          "username": "JohnSmith"
        }
      ]
    }
    ```

### Log In a User

**Description:** Logs in a current user with valid credentials and returns the current user's information.

- **Require Authentication:** No

- **Request:**
  - **Method:** POST
  - **URL:** `/api/login`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- **Error Response: All errors**
  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "errors": "Invalid email or password"
    }
    ```

### Sign Up a User

**Description:** Creates a new user, logs them in as the current user, and returns the current user's information.

- **Require Authentication:** No

- **Request:**
  - **Method:** POST
  - **URL:** `/api/signup`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- **Error Response: All errors**
  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "errors": "Invalid user data"
    }
    ```

### Log Out a User

**Description:** Logs out a user.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** POST
  - **URL:** `/api/logout`

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "message": "User logged out successfully"
    }
    ```

## Retrieve the list of available personal finance tools

**Description:** Retrieves the list of available personal finance tools for a user.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "tools": {
        "bills": [
          {
            "id": 1,
            "userId": 1,
            "billName": "Electricity Bill",
            "paymentLink": "https://example.com/pay",
            "dueDate": "2023-09-30",
            "billAmount": 100,
            "categoryId": 2,
            "budgetId": 1,
            "created_at": "2023-09-10 10:00:00",
            "updated_at": "2023-09-10 10:00:00"
          }
        ],
        "budgets": [
          {
            "id": 1,
            "userId": 1,
            "budgetAmount": 2000,
            "resetDate": "2023-10-01",
            "created_at": "2023-09-11 12:00:00",
            "updated_at": "2023-09-11 12:00:00"
          }
        ],
        "reminders": [
          {
            "id": 1,
            "userId": 1,
            "billId": 1,
            "reminderDate": "2023-09-25",
            "reminder": "Remember to pay your electricity bill",
            "created_at": "2023-09-12 15:00:00",
            "updated_at": "2023-09-12 15:00:00"
          }
        ],
        "savingsGoals": [
          {
            "id": 1,
            "userId": 1,
            "goalName": "Vacation Fund",
            "targetAmount": 5000,
            "currentAmount": 2500,
            "status": "In Progress",
            "created_at": "2023-09-13 09:00:00",
            "updated_at": "2023-09-13 09:00:00"
          }
        ]
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Not Found",
      "message": "No personal finance tools found for the user."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

## Retrieve a list of bills

**Description:** Retrieve a list of bills for a user.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/bills`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "bills": [
        {
          "id": 1,
          "userId": 1,
          "billName": "Electricity Bill",
          "paymentLink": "https://example.com/pay",
          "dueDate": "2023-09-30",
          "billAmount": 100,
          "categoryId": 2,
          "budgetId": 1,
          "created_at": "2023-09-10 10:00:00",
          "updated_at": "2023-09-10 10:00:00"
        }
      ]
    }
    ```

- **Error Response:**
  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Not Found",
      "message": "No bills found for the user."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

## Create a new bill

**Description:** Create a new bill.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** POST
  - **URL:** `/api/dashboard/tools/bills`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "userId": 1,
      "billName": "Water Bill",
      "paymentLink": "https://example.com/pay",
      "dueDate": "2023-10-15",
      "billAmount": 75,
      "categoryId": 1,
      "budgetId": 2
    }
    ```

- **Successful Response:**
  - **Status Code:** 201
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "bill": {
        "id": 3,
        "userId": 1,
        "billName": "Water Bill",
        "paymentLink": "https://example.com/pay",
        "dueDate": "2023-10-15",
        "billAmount": 75,
        "categoryId": 1,
        "budgetId": 2,
        "created_at": "2023-09-14 11:00:00",
        "updated_at": "2023-09-14 11:00:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 400
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Bad Request",
      "message": "Invalid request data."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

## Retrieve a specific bill

**Description:** Retrieve a specific bill by its ID.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/bills/:billId`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "bill": {
        "id": 1,
        "userId": 1,
        "billName": "Electricity Bill",
        "paymentLink": "https://example.com/pay",
        "dueDate": "2023-09-30",
        "billAmount": 100,
        "categoryId": 2,
        "budgetId": 1,
        "created_at": "2023-09-10 10:00:00",
        "updated_at": "2023-09-10 10:00:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Not Found",
      "message": "The specified bill does not exist."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

## Update a specific bill

**Description:** Update a specific bill.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** PUT
  - **URL:** `/api/dashboard/tools/bills/:billId`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "billName": "Updated Electricity Bill",
      "paymentLink": "https://example.com/pay/update",
      "dueDate": "2023-10-15",
      "billAmount": 120,
      "categoryId": 3,
      "budgetId": 2
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "bill": {
        "id": 1,
        "userId": 1,
        "billName": "Updated Electricity Bill",
        "paymentLink": "https://example.com/pay/update",
        "dueDate": "2023-10-15",
        "billAmount": 120,
        "categoryId": 3,
        "budgetId": 2,
        "created_at": "2023-09-10 10:00:00",
        "updated_at": "2023-09-15 14:30:00"
      }
    }
    ```

## Delete a specific bill

**Description:** Delete a specific bill.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** DELETE
  - **URL:** `/api/dashboard/tools/bills/:billId`

- **Successful Response:**
  - **Status Code:** 204

- **Error Response:**

  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Not Found",
      "message": "The specified bill does not exist."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

### Budget
### Retrieve the user's budget

**Description:** Retrieve the user's budget.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/budget`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "budget": {
        "id": 1,
        "userId": 1,
        "budgetAmount": 2000,
        "resetDate": "2023-10-01",
        "created_at": "2023-09-11 12:00:00",
        "updated_at": "2023-09-11 12:00:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Not Found",
      "message": "Budget not found for the user."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

### Create a new budget category

**Description:** Create a new budget category.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** POST
  - **URL:** `/api/dashboard/tools/budget/category`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "userId": 1,
      "categoryName": "Groceries"
    }
    ```

- **Successful Response:**
  - **Status Code:** 201
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "budgetCategory": {
        "id": 1,
        "userId": 1,
        "categoryName": "Groceries",
        "created_at": "2023-09-14 11:00:00",
        "updated_at": "2023-09-14 11:00:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 400
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Bad Request",
      "message": "Invalid request data."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

### Update a specific budget category

**Description:** Update a specific budget category.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** PUT
  - **URL:** `/api/dashboard/tools/budget/category/:categoryId`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "categoryName": "Updated Groceries"
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "budgetCategory": {
        "id": 1,
        "userId": 1,
        "categoryName": "Updated Groceries",
        "created_at": "2023-09-14 11:00:00",
        "updated_at": "2023-09-15 14:30:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 400
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Bad Request",
      "message": "Invalid request data."
    }
    ```

  - **Status Code:** 401
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Unauthorized",
      "message": "Authentication failed."
    }
    ```

  - **Status Code:** 404
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "error": "Not Found",
      "message": "Budget category not found."
    }
    ```

### Delete a specific budget category

**Description:** Delete a specific budget category.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** DELETE
  - **URL:** `/api/dashboard/tools/budget/category/:categoryId`

- **Successful Response:**
  - **Status Code:** 204

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Budget category not found."
      }
      ```


### Savings Goals
### Retrieve a list of savings goals

**Description:** Retrieve a list of savings goals.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/savings-goals`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "savingsGoals": [
        {
          "id": 1,
          "userId": 1,
          "goalName": "Vacation Fund",
          "targetAmount": 5000,
          "currentAmount": 2500,
          "status": "In Progress",
          "created_at": "2023-09-13 09:00:00",
          "updated_at": "2023-09-13 09:00:00"
        }
      ]
    }
    ```

- **Error Response:**
  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "No savings goals found for the user."
      }
      ```

  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

### Create a new savings goal

**Description:** Create a new savings goal.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** POST
  - **URL:** `/api/dashboard/tools/savings-goals`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "userId": 1,
      "goalName": "Vacation Fund",
      "targetAmount": 5000,
      "currentAmount": 2500,
      "status": "In Progress"
    }
    ```

- **Successful Response:**
  - **Status Code:** 201
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "savingsGoal": {
        "id": 2,
        "userId": 1,
        "goalName": "Vacation Fund",
        "targetAmount": 5000,
        "currentAmount": 2500,
        "status": "In Progress",
        "created_at": "2023-09-14 14:30:00",
        "updated_at": "2023-09-14 14:30:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 400
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Bad Request",
        "message": "Invalid request data."
      }
      ```

  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

### Retrieve a specific savings goal

**Description:** Retrieve a specific savings goal by its ID.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/savings-goals/:goalId`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "savingsGoal": {
        "id": 1,
        "userId": 1,
        "goalName": "Vacation Fund",
        "targetAmount": 5000,
        "currentAmount": 2500,
        "status": "In Progress",
        "created_at": "2023-09-13 09:00:00",
        "updated_at": "2023-09-13 09:00:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Savings goal not found."
      }
      ```

### Update a specific savings goal

**Description:** Update a specific savings goal.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** PUT
  - **URL:** `/api/dashboard/tools/savings-goals/:goalId`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "goalName": "Updated Vacation Fund",
      "targetAmount": 6000,
      "currentAmount": 3000,
      "status": "In Progress"
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "savingsGoal": {
        "id": 1,
        "userId": 1,
        "goalName": "Updated Vacation Fund",
        "targetAmount": 6000,
        "currentAmount": 3000,
        "status": "In Progress",
        "created_at": "2023-09-13 09:00:00",
        "updated_at": "2023-09-14 15:30:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Savings goal not found."
      }
      ```

  - **Status Code:** 400
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Bad Request",
        "message": "Invalid request data."
      }
      ```

### Delete a specific savings goal

**Description:** Delete a specific savings goal.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** DELETE
  - **URL:** `/api/dashboard/tools/savings-goals/:goalId`

- **Successful Response:**
  - **Status Code:** 204 (No Content)

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Savings goal not found."
      }
      ```

### Reminders
### Retrieve a list of reminders

**Description:** Retrieve a list of reminders for a user.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/reminders`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "reminders": [
        {
          "id": 1,
          "userId": 1,
          "billId": 1,
          "savingsId": null,
          "reminderDate": "2023-09-25",
          "reminder": "Remember to pay your electricity bill",
          "created_at": "2023-09-12 15:00:00",
          "updated_at": "2023-09-12 15:00:00"
        }
      ]
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "No reminders found."
      }
      ```

### Create a new savings reminder

**Description:** Create a new savings reminder.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** POST
  - **URL:** `/api/dashboard/tools/reminders`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "userId": 1,
      "savingsId": 2,
      "reminderDate": "2023-09-25",
      "reminder": "Remember to add $100 to your vacation fund."
    }
    ```

- **Successful Response:**
  - **Status Code:** 201 (Created)
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "reminder": {
        "id": 3,
        "userId": 1,
        "billId": null,
        "savingsId": 2,
        "reminderDate": "2023-09-25",
        "reminder": "Remember to add $100 to your vacation fund.",
        "created_at": "2023-09-14 11:30:00",
        "updated_at": "2023-09-14 11:30:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 400
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Bad Request",
        "message": "Invalid request data."
      }
      ```

### Retrieve a specific reminder

**Description:** Retrieve a specific reminder by its ID.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/tools/reminders/:reminderId`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "reminder": {
        "id": 1,
        "userId": 1,
        "billId": null,
        "savingsId": 2,
        "reminderDate": "2023-09-25",
        "reminder": "Remember to add $100 to your vacation fund.",
        "created_at": "2023-09-12 15:00:00",
        "updated_at": "2023-09-12 15:00:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Reminder not found."
      }
      ```

### Update a specific bill reminder

**Description:** Update a specific bill reminder.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** PUT
  - **URL:** `/api/dashboard/tools/reminders/:reminderId`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "billId": 1,
      "savingsId": null,
      "reminderDate": "2023-10-10",
      "reminder": "Updated reminder: Pay your electricity bill on time."
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "reminder": {
        "id": 1,
        "userId": 1,
        "billId": 1,
        "savingsId": null,
        "reminderDate": "2023-10-10",
        "reminder": "Updated reminder: Pay your electricity bill on time.",
        "created_at": "2023-09-12 15:00:00",
        "updated_at": "2023-09-14 10:30:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Reminder not found."
      }
      ```

### Delete a specific reminder

**Description:** Delete a specific reminder by its ID.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** DELETE
  - **URL:** `/api/dashboard/tools/reminders/:reminderId`

- **Successful Response:**
  - **Status Code:** 204 (No Content)

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "Reminder not found."
      }
      ```

## Security and Privacy
### Retrieve the user's account information

**Description:** Retrieve the user's account information.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** GET
  - **URL:** `/api/dashboard/account`
  - **Body:** None

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe",
        "created_at": "2023-09-10 08:00:00",
        "updated_at": "2023-09-15 14:30:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 404
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Not Found",
        "message": "User not found."
      }
      ```

### Change the user's password

**Description:** Change the user's password.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** PUT
  - **URL:** `/api/dashboard/account/password`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "currentPassword": "current_password_here",
      "newPassword": "new_password_here"
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:** (Updated user object)

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "username": "johndoe",
        "created_at": "2023-09-10 08:00:00",
        "updated_at": "2023-09-20 10:45:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 400
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Bad Request",
        "message": "Invalid current password."
      }
      ```

### Update the user's account information

**Description:** Update the user's account information.

- **Require Authentication:** Yes

- **Request:**
  - **Method:** PUT
  - **URL:** `/api/dashboard/account/info`
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:**

    ```json
    {
      "firstName": "new_first_name",
      "lastName": "new_last_name",
      "email": "new_email@example.com",
      "username": "new_username"
    }
    ```

- **Successful Response:**
  - **Status Code:** 200
  - **Headers:**
    - **Content-Type:** `application/json`
  - **Body:** (Updated user object)

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "new_first_name",
        "lastName": "new_last_name",
        "email": "new_email@example.com",
        "username": "new_username",
        "created_at": "2023-09-10 08:00:00",
        "updated_at": "2023-09-20 10:45:00"
      }
    }
    ```

- **Error Response:**
  - **Status Code:** 401
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Unauthorized",
        "message": "Authentication failed."
      }
      ```

  - **Status Code:** 400
    - **Headers:**
      - **Content-Type:** `application/json`
    - **Body:**

      ```json
      {
        "error": "Bad Request",
        "message": "Invalid email format."
      }
      ```