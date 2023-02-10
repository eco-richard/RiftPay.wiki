# API Documentation

## Bills
### Get all Bills
* Method: GET `/api/bills`

### Get details of a single bill
* Method: GET `/api/bills/:id`

### Create a Bill
* Method: POST `/api/bills/`

### Delete a Bill
* Method: DELETE `/api/bills/:id`

### Update a Bill
* Method: PUT`/api/bills/:id`

## Friendships

### Get all Friendships
* Method: GET `/api/friendships`

### Get a Single Friendship
* Method: GET `/api/friendships/:id`

### Create a Friendship
* Method: POST `/api/friendships`

### Delete a Friendship
* Method: DELETE `/api/friendships/:id`

## Comments
### Get all comments
* Method: GET `/api/bills/:billId/comments`

### Create a comment
* Method: POST `/api/bills/:billId/comments`

### Delete a comment
* Method: DELETE `/api//bills/:billId/comments/:id`

### Update a comment
* Method: PUT `/api//bills/:billId/comments/:id`

## Balances
### Get all balances
* Method: GET `/api/users/:userId/balance`

### Update balance
* Method: PUT `/api/friendships/:friendshipId/balance`