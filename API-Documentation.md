# API Documentation

## Transactions
### Get all Transactions of current user
* Method: GET `/api/transactions/current`

* Response Body: {

}

### Get details of a single Transaction
* Method: GET `/api/transactions/:transactionId`

### Create a Transaction
* Method: POST `/api/transactions/`

### Update a Transaction
* Method: PUT `/api/transactions/:transactionId`

### Delete a Transaction
* Method: DELETE `/api/transactions/:transactionId`

## Friends

### Get all User Friends
* Method: GET `/api/friends`

### Get a Single Friend Details
* Method: GET `/api/friends/:friendshipsId`

### Create a Friendship
* Method: POST `/api/friends/`

### Delete a Friendship
* Method: DELETE `/api/friendships/:friendshipsId`

## Comments
### Get all comments
* Method: GET `/api/transactions/:transactionId/comments`

### Create a comment
* Method: POST `/api/transactions/:transactionId/comments`

### Delete a comment
* Method: DELETE `/api/transactions/:transactionId/comments/:commentId`

### Update a comment
* Method: PUT `/api/transactions/:transactionId/comments/:commentId`

## Balances
### Get all balances
* Method: GET `/api/users/:userId/balance`

### Update balance
* Method: PUT `/api/friendships/:friendshipId/balance`