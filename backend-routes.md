HTML
GET / StaticPagesController#root
API Endpoints
users
POST /api/users - sign up
session
POST /api/session - log in
DELETE /api/session - log out
holdings
GET /api/holdings - returns all shares the user owns
stocks
GET /api/stocks/:id - return assets' ticker symbol
transactions
GET /api/user/:user_id/transactions - shows all transactions made by the user
POST /api/user/:user_id/transactions - creates transactions under the users history
