# API Documentation

## Transactions
### Get all Transactions of current user
* Method: GET `/api/transactions/current`

* Response Body:

    ```json
    {
      "Transactions": [
        {
          "id": 1,
          "creator_id": 1,
          "updater_id": 1,
          "cost": 100.00,
          "creation_method": "split_evenly",
          "description": "Thursday Lunch",
          "note": "Thanks for Lunch Paul!",
          "image": "blank.url",
          "created_at": "2023-02-09T23:44:00Z",
          "updated_at": "2023-02-09T23:44:00Z"
        }
      ]
    }
    ```

### Get details of a single Transaction
* Method: GET `/api/transactions/:transactionId`

* Response Body:

    ```json
    {
        "id": 1,
        "creator_id": 1,
        "updater_id": 1,
        "cost": 100.00,
        "creation_method": "split_evenly",
        "description": "Thursday Lunch",
        "note": "Thanks for Lunch Paul!",
        "image": "blank.url",
        "created_at": "2023-02-09T23:44:00Z",
        "updated_at": "2023-02-09T23:44:00Z",
        "comments":[
            {
                "id": 1,
                "user_id": 2,
                "transaction_id": 1,
                "content": "Just paid.",
                "created_at": "2023-02-09T23:44:00Z",
                "updated_at": "2023-02-09T23:44:00Z"
            }
        ],
        "bills": [
            {
                "id": 1,
                "loaner_id": 1,
                "debtor_id": 2,
                "friendship_id": 1,
                "amount": 50.00
            }
        ]
    }
    ```
### Create a Transaction
* Method: POST `/api/transactions/`

* Request Body:

    ```json
    {
        "cost": 100.00,
        "creation_method": "split_evenly",
        "description": "Thursday Lunch",
        "note": "Thanks for Lunch Paul!",
        "image": "blank.url",
    }
    ```

* Response Body:

    ```json
    {
        "id": 1,
        "creator_id": 1,
        "cost": 100.00,
        "creation_method": "split_evenly",
        "description": "Thursday Lunch",
        "note": "Thanks for Lunch Paul!",
        "image": "blank.url",
        "created_at": "2023-02-09T23:44:00Z",
        "updated_at": "2023-02-09T23:44:00Z"
    }
    ```

### Update a Transaction
* Method: PUT `/api/transactions/:transactionId`

* Request Body:

    ```json
    {
        "cost": 100.00,
        "creation_method": "split_evenly",
        "description": "Thursday Lunch",
        "note": "Thanks for Lunch Paul!",
        "image": "blank.url",
    }
    ```

* Response Body:

    ```json
    {
        "id": 1,
        "creator_id": 1,
        "cost": 100.00,
        "creation_method": "split_evenly",
        "description": "Thursday Lunch",
        "note": "Thanks for Lunch Paul!",
        "image": "blank.url",
        "created_at": "2023-02-09T23:44:00Z",
        "updated_at": "2023-02-09T23:44:00Z"
    }
    ```


### Delete a Transaction
* Method: DELETE `/api/transactions/:transactionId`

  * Response Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

## Friends

### Get all User Friends
* Method: GET `/api/friends`

  * Response Body:

    ```json
    {
      "friends": [
        {"first_name": "Demo", "last_name": "Smith", "id": "1"},
        {"first_name": "Marnie", "last_name": "Jones", "id": "2"}
      ]
    }
    ```

### Get a Single Friend Details
* Method: GET `/api/friends/:friendshipsId`

  * Response Body:

    ```json
    {
        "balance": "0",
        "first_name": "Marnie",
        "id": "2",
        "last_name": "Jones"
    }
    ```

### Create a Friendship
* Method: POST `/api/friends/`

  * Response Body:

    ```json
    {
        {"first_name": "user.first_name.title()", "last_name": "user.last_name.title()", "id": "id"}
    }
    ```

### Delete a Friendship
* Method: DELETE `/api/friendships/:friendshipsId`

  * Response Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

## Comments

### Get all comments by transaction id
* Method: GET `/api/transactions/:transactionId/comments`

  * Response Body:

    ```json
    {
        "Comments": [
            {
                "id": 1,
                "user_id": 2,
                "transaction_id": 1,
                "content": "Thanks for Lunch Paul!",
                "created_at": "2023-02-09T23:44:00Z",
                "updated_at": "2023-02-09T23:44:00Z"
            }
        ]
    }
    ```

### Create a comment
* Method: POST `/api/transactions/:transactionId/comments`

  * Request Body:

    ```json
    {
        "content": "Thanks for lunch Paul!"
    }
    ```


  * Response Body:

    ```json
    {
        "id": 1,
        "user_id": 2,
        "transaction_id": 1,
        "content": "Thanks for Lunch Paul!",
        "created_at": "2023-02-09T23:44:00Z",
        "updated_at": "2023-02-09T23:44:00Z"
    }
    ```

### Delete a comment
* Method: DELETE `/api/transactions/:transactionId/comments/:commentId`

  * Response Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

### Update a comment
* Method: PUT `/api/transactions/:transactionId/comments/:commentId`

  * Request Body:

    ```json
    {
        "content": "Thanks for lunch Paul!"
    }
    ```


  * Response Body:

    ```json
    {
        "id": 1,
        "user_id": 2,
        "transaction_id": 1,
        "content": "Thanks for Lunch Paul!",
        "created_at": "2023-02-09T23:44:00Z",
        "updated_at": "2023-02-09T23:44:00Z"
    }
    ```

## Balances

### Get Total Balance
* Method: GET `/api/users/:userId/balance`

  * Response Body:

    ```json
    {

    }
    ```

### Get Friend Balance
* Method: GET`/api/friendships/:friendshipId/balance`

  * Response Body:

    ```json
    {

    }
    ```

### Update Balance
* Method: PUT `/api/friendships/:friendshipId/balance`

  * Response Body:

    ```json
    {

    }
    ```
