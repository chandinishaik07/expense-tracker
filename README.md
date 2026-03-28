# Expense Tracker

A full stack expense tracking web application built with Node.js, Express, MongoDB and JWT authentication.

## Features
- User registration and login with JWT authentication
- Add and delete expenses
- Filter expenses by category
- Auto-calculated total expenses
- Data saved to MongoDB Atlas
- Protected routes — only logged in users can access their data

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas, Mongoose
- **Auth:** JWT, bcrypt

## How to Run
1. Clone the repo
2. Run `npm install`
3. Create a `.env` file with:
```
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```
4. Run `node server.js`
5. Open `http://localhost:3000`
