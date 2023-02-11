# Store

## store
```JS
store = {
```

### session
    session: {
        user: {
            userData
        }
    },
### friends
    friends: {
        allFriends: {
            [friendshipId]: {
                friendshipData,
                Friend: {
                    friendData
                }
            }
        },
        singleFriend: {
            friendshipData,
            Friend: {
                friendData
            },
            Transactions: [transactionsData]
        }
    },
### transactions
    transactions: {
        allUserTransactions: {
            [transactionId]: {
                transactionData,
            }
        },
        singleUserTransaction: {
            transactionData,
            TransactionUsers: [TransactionUsersData],
            Comments: [commentsData]
        }
    },
### balance
    balance: {
        totalBalance: {
            IsOwed: {
                isOwedData
            }
            Owe: {
                oweData
            }
        },
        friendshipBalance: {
            friendshipData
        }
    },
### comments
    comments: {
        transactionComments: {
            [commentId]: {
                commentData
            }
        }
        singleComment: {
            commentData
        }
    }
```JS
}
```
