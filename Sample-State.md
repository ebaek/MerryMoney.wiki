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
        portfolioId: 33,
      },
      37: {
        id: 37,
        username: "batman34",
        first_name: "Bob",
        last_name: "Kim",
        email: "bobkim465@gmail.com",
        watchListIds: [3, 13, 100, 188],
        portfolioId: 12,
      },
      10: {
        id: 10,
        username: "wolfofwallst12",
        first_name: "Matt",
        last_name: "Damon",
        email: "financeguy333@yahoo.com",
        watchListIds: [2, 4],
        portfolioId: 77,
      },
    },
    companies: {
      11: {
        id: 11,
        company_name: "Snapchat",
        ticker: "SNAP",
        ceo: "Evan Spiegel",
        market_cap: 23848000,
        pe_ratio: null,
        dividend_yield: 0.00,
        fiftytwo_high: 17.61,
        fiftytwo_low: 4.82,
        avg_vol: 29110000,
      },
      343: {
        id: 343,
        company_name: "Tesla",
        ticker: "TSLA",
        ceo: "Elon Musk",
        market_cap: 45430000000,
        pe_ratio: null,
        dividend_yield: 0.00,
        fiftytwo_high: 387.46,
        fiftytwo_low: 176.99,
        avg_vol: 7840000,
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

    portfolios: {
      2: {
        id: 2,
        user_id: 33,
        companyIds: [11, 15],
        watcherId: 12,
      },
      34: {
        id: 34,
        user_id: 12,
        companyIds: [343, 11, 15],
        watcherId: 37,
      },
      67: {
        id: 67,
        user_id: 10,
        companyIds: [343, 33],
        watcherId: 10,
      },
    },

    positions: {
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