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