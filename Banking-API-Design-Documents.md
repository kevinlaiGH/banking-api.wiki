Welcome to the banking-api wiki!

# Backend Routes

## API Endpoints

### `api`
+ `GET /api` - list all the accounts that user has
+ `POST /api/register` - sign up

### `login`
+ `POST /api/login` - log in
+ `DELETE /api/login` - log out

### `account`
+ `GET /api/account` - check balance
+ `POST /api/account/withdraw` - withdraw money
+ `POST /api/account/deposit` - deposit money
+ `POST /api/account/deposit` - send money to another account
