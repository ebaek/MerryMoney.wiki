```
{
  entities: {
    users: {
      12: {
        id: 12,
        username: "robinhood88",
        first_name: "Rob",
        last_name: "Hood",
        email: "robhood@gmail.com",
        watchListIds: [11, 83, 90],
      },
      37: {
        id: 37,
        username: "batman34",
        first_name: "Bob",
        last_name: "Kim",
        email: "bobkim465@gmail.com",
        watchListIds: [3, 13, 100, 188],
      },
      10: {
        id: 10,
        username: "wolfofwallst12",
        first_name: "Matt",
        last_name: "Damon",
        email: "financeguy333@yahoo.com",
        watchListIds: [2, 4],
      },
    },
    companies: {
      11: {
        id: 11,
        ticker: "SNAP",
      },
      343: {
        id: 343,
        ticker: "TSLA",
      },
    },
    watchlists: {
      42: {
        id: 42,
        companyIds: [11, 15, 18],
        watcherId: 12,
      },
      84: {
        id: 84,
        companyIds: [343],
        watcherId: 12,
      },
      47: {
        id: 47,
        companyIds: [343, 11],
        watcherId: 37,
      },
    },

    transactions: {
      12: {
        id: 12,
        user_id: 33,
        companyId: 11,
        date: "05-15-12",
        purchase_price: 33.15,
      },
      14: {
        id: 14,
        user_id: 12,
        companyId: 15,
        date: "02-5-18",
       purchase_price: 88.35,
      },
      17: {
        id: 17,
        user_id: 10,
        companyId: 343,
        date: "07-15-19",
        purchase_price: 20.23,
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [
      "Incorrect username/password combination"
    ],
    positionForm: [
      "Insufficient amount of money"
    ],
  },
  session: { currentUserId: 10
  }
}
```