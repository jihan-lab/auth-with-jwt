# Auth with JWT: Access + Refresh Tokens

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-Sequelize-4479A1?logo=mysql&logoColor=white)

A full-stack implementation of the **access token + refresh token** pattern. It has an Express + Sequelize API and a React client that refreshes its token silently.

## How it works

```mermaid
sequenceDiagram
    participant C as React client
    participant A as Express API
    participant DB as MySQL

    C->>A: POST /login (email, password)
    A->>DB: verify bcrypt hash, store refresh token
    A-->>C: accessToken (short-lived, JSON) + refreshToken (httpOnly cookie, 1 day)
    C->>A: GET /users  Authorization: Bearer accessToken
    Note over C: before each request, an axios interceptor<br/>checks the access token's exp
    C->>A: GET /token (cookie sent automatically)
    A->>DB: refresh token exists for this user?
    A-->>C: new accessToken
    C->>A: DELETE /logout
    A->>DB: clear stored refresh token
    A-->>C: clear cookie
```

- **Short-lived access tokens** are kept in memory on the client, never in `localStorage`. The lifetime is deliberately tiny in this demo (seconds), so you can watch refreshes happen
- The **refresh token** lives in an **httpOnly cookie**, so page scripts can't read it. It is also stored server-side, which means **logout revokes it**
- An **axios request interceptor** decodes the access token's `exp` and calls `/token` before it expires
- Passwords are hashed with **bcrypt**, and `GET /users` only returns `id`, `name` and `email`

## API

| Method | Path      | Auth            | Description                               |
| ------ | --------- | --------------- | ----------------------------------------- |
| POST   | `/users`  | none            | Register                                  |
| POST   | `/login`  | none            | Returns an access token, sets the refresh cookie |
| GET    | `/token`  | refresh cookie  | New access token                          |
| GET    | `/users`  | Bearer token    | List users                                |
| DELETE | `/logout` | refresh cookie  | Revoke the refresh token                  |

## Run locally

Requires Node.js and MySQL.

```bash
cd backend
cp .env.example .env     # set ACCESS_TOKEN_SECRET and REFRESH_TOKEN_SECRET
npm install
node index.js            # API on :5000

cd ../frontend
npm install
npm start                # http://localhost:3000
```

## What I'd improve today

- **Rotate** refresh tokens on every use and detect reuse
- Set `secure` and `sameSite` on the cookie, and add CSRF protection for the cookie-authenticated endpoints
- Return `401` with one generic message for both unknown email and wrong password (avoid user enumeration)
- Validate input and add tests
