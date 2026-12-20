# Blogs

A blog application with a React client and an Express and MongoDB API. Users sign up, log in, and create posts with an image.

## Features

- Sign up and log in, with email and password validation, bcrypt password hashing and JWT authentication
- Create, view, update and delete posts, with image upload
- List users, view a profile, update username, email and about text, delete an account
- Request a password reset and set a new password through a token link

## Built with

- Client: React, React Router, Material UI, Axios, react-datepicker, react-images-upload
- Backend: Express, Mongoose, jsonwebtoken, bcryptjs, express-validator, multer, dotenv

## Project structure

```
backend/
  app.js         Express setup, upload handling, database connection
  controller/    Post and user handlers
  middleware/    JWT check
  models/        Post and User schemas
  routes/        Post and user routes
  uploads/       Uploaded images
client/
  src/Routes.js  Client routes
  src/components Navbar, Posts and User pages
```

## Getting started

A MongoDB database is required.

Backend, on port 8080:

```
cd backend
npm install
npm start
```

Client, on port 3000:

```
cd client
npm install
npm start
```

## Environment variables

Create `backend/.env` with:

| Name | Purpose |
| --- | --- |
| `MONOGO_DB_URI` | MongoDB connection string (spelled this way in the code) |
| `JWT_KEY` | Key used to sign and verify login tokens |

## Status and limitations

Learning project from 2020. It uses older library versions.

- The code that sends emails is commented out, so the password reset token is stored in the database but not sent to the user.
- The API address `http://localhost:8080` is hardcoded in the client.
- Users and posts are both deleted through `DELETE /delete/:id`. The user route is registered first, so it also receives post delete requests.
- The user routes and the delete routes do not check the login token.
