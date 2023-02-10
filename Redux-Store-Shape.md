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
                [user1_Id]: {
                    userData
                },
                [user2_Id]: {
                    userData
                },
                balance
            }
        },
        singleFriend: {
            friendshipData,
            bills: {
                [billId]: {
                    billData
                }
            }
        }
    },
}
```