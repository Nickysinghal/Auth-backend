# BackendAuthToken

A small Express and MongoDB backend demonstrating user registration and JWT-based authentication with an HTTP cookie.

## Requirements

- Node.js and npm
- MongoDB (local or hosted)

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root:

   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/backendauthtoken
   JWT_SECRET=replace-with-a-long-random-secret
   ```

   Set `MONGO_URI` to your MongoDB connection string. Keep `JWT_SECRET` private and do not commit `.env`.

3. Start the server:

   ```bash
   node server.js
   ```

   The server listens on port `3000`.

## API

All request and response bodies use JSON unless noted otherwise.

### Register

`POST /api/auth/register`

Request body:

```json
{
  "username": "alex",
  "email": "alex@example.com",
  "password": "your-password"
}
```

On success, returns `201`, sets a `token` cookie containing a signed JWT, and responds with a success message and the created user. If the email already exists, returns `409`.

### Inspect cookies

`GET /api/auth/test`

Returns a test message and the cookies received with the request. This is a development/test endpoint.

### Create post (authentication check)

`POST /api/post/create`

Send the `token` cookie returned by registration. Returns `401` if the cookie is missing or the token is invalid; otherwise returns `Post created successfully`. This route currently validates the token but does not store a post.

## Current limitations

- There is no `npm start` script or configured test suite; start the app with `node server.js`.
- Registration currently stores passwords as provided and returns the created user object. This is a learning/demo implementation and should not be deployed as-is. Hash passwords, avoid returning password data, and configure secure cookie options before using it with real accounts.