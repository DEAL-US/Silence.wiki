Silence includes two default endpoints that can be used to handle authentication: `/login` and `/register`. In order to use them, **you must configure the `USER_AUTH_DATA` parameter** in your [project's settings](Silence-2-–-Available-configuration-settings) to let Silence know which table in your schema contains your user's data, as well as the columns of that table that are used as identifier and password.

For example, let us assume that you have a `Users` table containing the columns `(userId, username, password, email)` and that you want to set up your project to use `username` as the identifier field and `password` as the password field. The correct configuration in this case would be:

```py
USER_AUTH_DATA = {
    "table": "Users",
    "identifier": "username",
    "password": "password",
}
```

## Register
If `ENABLE_REGISTER` is enabled in your project (which it is by default), Silence will deploy a `/register` endpoint to enable users to register in your application. This endpoint must be accessed through a HTTP `POST` request, including the desired fields in the request body, and it takes care of:

- Ensuring that the request contains at least the identifier and password fields specified in `USER_AUTH_DATA.identifier` and `USER_AUTH_DATA.password`
- Ensuring that the identifier does not exist already in the users table specified in `USER_AUTH_DATA.table`
- Hashing the submitted password and storing it safely in the database
- Starting a new session if the register is successful, returning a session token and the user data

Following the previous example, you can register a new user in your application by sending the following request:

```json
POST /api/register
Content-Type: application/json
{"username": "new_user", "password": "123456", "email": "newuser@example.com"}

(200 OK)
{
  "sessionToken": ".eJwl[...]7qMo",
  "user": {
    "email": "newuser@example.com",
    "userId": 5,
    "username": "new_user"
  }
}
```

On a successful registration, Silence returns the generated user's data and a session token. This token is used to access restricted endpoints, see [Restricting endpoint access](Silence-2-–-Restricting-endpoint-access).

Future attempts to register with the same identifier will meet an error:

```json
POST /api/register
Content-Type: application/json
{"username": "new_user", "password": "123456", "email": "newuser@example.com"}

(400 BAD REQUEST)
{
  "code": 400,
  "message": "There already exists another user with that username"
}
```

Please note that, in order to be flexible and support any possible table, `/register` assumes that all fields received in the request exist in the users table, and it will try to insert values in them. Any received fields that have no matching columns in the specified table will be ignored.

## Login
If `ENABLE_LOGIN` is enabled (which it is by default), Silence will deploy a `/login` endpoint to enable users to log in in your application. This endpoint must be accessed through a HTTP `POST` request, including the identifier and password fields in the request body.

Like `/register`, the `/login` endpoint uses the table and columns specified in the `USER_AUTH_DATA` setting and expects to receive the identifier and password fields in the POST body. `/login` receives a clear-text password and compares it against the hashed version in the database:

```json
POST /api/login
Content-Type: application/json
{"username": "new_user", "password": "123456"}

(200 OK)
{
  "sessionToken": ".eJwl[...]WKXc",
  "user": {
    "email": "newuser@example.com",
    "userId": 5,
    "username": "new_user"
  }
}
```

On a successful login, the response data is the same as in `/register`.