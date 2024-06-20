## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All Endpoints That Require Authentication

All endpoints that require a current user to be logged in.

* **Request**: Endpoints that require authentication
* **Error Response**: Require authentication
  * **Status Code**: 401
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All Endpoints That Require Proper Authorization

All endpoints that require authentication and the current user does not have the correct role(s) or permission(s).

* **Request**: Endpoints that require proper authorization
* **Error Response**: Require proper authorization
  * **Status Code**: 403
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* **Require Authentication**: false
* **Request**:
  * **Method**: GET
  * **URL**: `/api/session`
  * **Body**: none

* **Successful Response When There Is a Logged in User**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "buyingPower": 1000.00
      }
    }
    ```

* **Successful Response When There Is No Logged in User**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's information.

* **Require Authentication**: false
* **Request**:
  * **Method**: POST
  * **URL**: `/api/session`
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "buyingPower": 1000.00
      }
    }
    ```

* **Error Response: Invalid Credentials**
  * **Status Code**: 401
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* **Error Response: Body Validation Errors**
  * **Status Code**: 400
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user's information.

* **Require Authentication**: false
* **Request**:
  * **Method**: POST
  * **URL**: `/api/users`
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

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

* **Error Response: User Already Exists With the Specified Email**
  * **Status Code**: 500
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* **Error Response: User Already Exists With the Specified Username**
  * **Status Code**: 500
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* **Error Response: Body Validation Errors**
  * **Status Code**: 400
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Portfolio

### View Portfolio

Allows users to view their portfolio (holdings).

* **Require Authentication**: true
* **Request**:
  * **Method**: GET
  * **URL**: `/api/portfolio`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "portfolio": [
        {
          "securityId": 1,
          "symbol": "AAPL",
          "name": "Apple Inc.",
          "shares": 10,
          "purchasePrice": 150.00,
          "currentPrice": 160.00,
          "purchaseDate": "2021-11-19T20:39:36Z"
        }
      ]
    }
    ```

### Add Funds to Portfolio

Allows users to add fake money to their buying power.

* **Require Authentication**: true
* **Request**:
  * **Method**: PUT
  * **URL**: `/api/portfolio/funds`
  * **Body**:

    ```json
    {
      "amount": 500.00
    }
    ```

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "userId": 1,
      "newBuyingPower": 1500.00,
      "updatedAt": "2021-11-19T20:39:36Z"
    }
    ```

### Delete Portfolio (Selling Stocks)

Allows users to sell all stocks in their portfolio, effectively deleting it.

* **Require Authentication**: true
* **Request**:
  * **Method**: DELETE
  * **URL**: `/api/portfolio`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 204
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**: none

## Stock Details

### View Stock Details

Allows users to view details of a selected stock.

* **Require Authentication**: true
* **Request**:
  * **Method**: GET
  * **URL**: `/api/stocks/{stockId}`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "stock": {
        "id": 1,
        "name": "Apple Inc.",
        "symbol": "AAPL",
        "price": 160.00
      }
    }
    ```

### Purchase Stock

Allows users to purchase stocks and add them to their portfolio.

* **Require Authentication**: true
* **Request**:
  * **Method**: POST
  * **URL**: `/api/stocks/{stockId}/purchase`
  * **Body**:

    ```json
    {
      "userId": 1,
      "shares": 10,
      "purchasePrice": 160.00
    }
    ```

* **Successful Response**
  * **Status Code**: 201
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "transaction": {
        "id": 1,
        "userId": 1,
        "securityId": 1,
        "shares": 10,
        "transactionType": "buy",
        "transactionPrice": 160.00,
        "transactionDate": "2021-11-19T20:39:36Z"
      }
    }
    ```

### Update Purchase Amount

Allows users to update the amount of stocks they want to purchase.

* **Require Authentication**: true
* **Request**:
  * **Method**: PUT
  * **URL**: `/api/stocks/{stockId}/purchase/{transactionId}`
  * **Body**:

    ```json
    {
      "shares": 15
    }
    ```

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "transaction": {
        "id": 1,
        "userId": 1,
        "securityId": 1,
        "shares": 15,
        "transactionType": "buy",
        "transactionPrice": 160.00,
        "transactionDate": "2021-11-19T20:39:36Z"
      }
    }
    ```

### Delete Stock from Order

Allows users to delete stocks from their order.

* **Require Authentication**: true
* **Request**:
  * **Method**: DELETE
  * **URL**: `/api/stocks/{stockId}/purchase/{transactionId}`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 204
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**: none

## Watchlist

### View Watchlist

Allows users to view all of their watched stocks.

* **Require Authentication**: true
* **Request**:
  * **Method**: GET
  * **URL**: `/api/watchlists`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "watchlists": [
        {
          "id": 1,
          "name": "Tech Stocks",
          "userId": 1,
          "createdAt": "2021-11-19T20:39:36Z",
          "securities": [
            {
              "id": 1,
              "name": "Apple Inc.",
              "symbol": "AAPL",
              "price": 160.00
            }
          ]
        }
      ]
    }
    ```

### Add Stock to Watchlist

Allows users to add a stock to their watchlist.

* **Require Authentication**: true
* **Request**:
  * **Method**: POST
  * **URL**: `/api/watchlists/{watchlistId}/securities`
  * **Body**:

    ```json
    {
      "securityId": 1
    }
    ```

* **Successful Response**
  * **Status Code**: 201
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "watchlistId": 1,
      "securityId": 1
    }
    ```

### Remove Stock from Watchlist

Allows users to remove a stock from their watchlist.

* **Require Authentication**: true
* **Request**:
  * **Method**: DELETE
  * **URL**: `/api/watchlists/{watchlistId}/securities/{securityId}`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 204
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**: none

## Search

### Search Stocks

Allows users to search for a stock by name and view the results of their search.

* **Require Authentication**: true
* **Request**:
  * **Method**: GET
  * **URL**: `/api/search`
  * **Query Parameters**:
    * `query`: The search term to look for in stock names.
  * **Body**: none

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "results": [
        {
          "id": 1,
          "name": "Apple Inc.",
          "symbol": "AAPL",
          "price": 160.00
        },
        {
          "id": 2,
          "name": "Microsoft Corporation",
          "symbol": "MSFT",
          "price": 250.00
        }
      ]
    }
    ```

* **Error Response: No Stocks Found**
  * **Status Code**: 404
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "message": "No stocks found for the given search term"
    }
    ```

## Transactions

### View Transaction History

Allows users to view their transaction history.

* **Require Authentication**: true
* **Request**:
  * **Method**: GET
  * **URL**: `/api/transactions`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 200
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "transactions": [
        {
          "id": 1,
          "userId": 1,
          "securityId": 1,
          "shares": 10,
          "transactionType": "buy",
          "transactionPrice": 150.00,
          "transactionDate": "2021-11-19T20:39:36Z"
        }
      ]
    }
    ```

### Order Stocks

Allows users to "order" stocks at a certain time/frequency.

* **Require Authentication**: true
* **Request**:
  * **Method**: POST
  * **URL**: `/api/transactions/order`
  * **Body**:

    ```json
    {
      "userId": 1,
      "securityId": 1,
      "shares": 10,
      "transactionType": "buy",
      "transactionPrice": 150.00,
      "orderFrequency": "weekly"
    }
    ```

* **Successful Response**
  * **Status Code**: 201
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**:

    ```json
    {
      "order": {
        "orderId": 1,
        "userId": 1,
        "securityId": 1,
        "shares": 10,
        "transactionType": "buy",
        "transactionPrice": 150.00,
        "orderFrequency": "weekly",
        "createdAt": "2021-11-19T20:39:36Z"
      }
    }
    ```

### Cancel Transaction

Allows users to cancel transactions.

* **Require Authentication**: true
* **Request**:
  * **Method**: DELETE
  * **URL**: `/api/transactions/{transactionId}`
  * **Body**: none

* **Successful Response**
  * **Status Code**: 204
  * **Headers**:
    * `Content-Type: application/json`
  * **Body**: none
