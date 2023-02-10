# Store
```JS
store = {
    session: {
        user: {
            userData
        }
    },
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
            Bills: [billsData]
        }
    },
    bills: {
        allBills: {
            [billId]: {
                billData,
                Friend: {
                    friendData
                }
            },
        },
        singleBill: {
            billData,
            Friend: {
                friendData
            },
            Comments: [commentsData]
        }
    },
    balance: {
        totalBalance: {
            Balance: {
                balanceData
            },
            IsOwed: {
                isOwedData
            }
        },
        friendshipBalance: {
            friendshipData,
            IsOwed: {
                isOwedData
            }
        }
    },
    comments: {
        billComments: {
            [commentId]: {
                commentData
            }
        }
    }
}
```