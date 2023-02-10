# Store
```JS
## store
store = {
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
            Bills: [billsData]
        }
    },
    ### bills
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
    ### balance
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
    ### comments
    comments: {
        billComments: {
            [commentId]: {
                commentData
            }
        }
    }
}
```