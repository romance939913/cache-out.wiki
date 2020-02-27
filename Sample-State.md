```Javascript
{
  entities: {
    users: {
      53: {
        id: 53,
        username: "Warren Buffet",
        email: "warrenbuffet@berkshirehathaway.com,  
        cash: 10000000      
      }
    },
    watchList: {
      1: {
        id: 1,
        user_id: 53,
        stock_id: 11,
      }
    },
    stocks: {
      11: {
        id: 11,
        ticker: "appl",
      }
    }
    transactions: {
      10: {
        id: 10,
        transaction_amt: 0,
        transaction_price: 289.34,
        total_shares: 15,
        user_id: 53,
        ticker_id: 1,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    transactionForm: ["Not enough available buying power"],
    tickerSearchForm: ["That is not a valid ticker"]
  },
  session: { currentUserId: 25 }
}```