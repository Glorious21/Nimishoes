# Nimishoes Website

A simple web application for Nimishoes, featuring user authentication and MongoDB as the database.

---

## Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Atlas)
- **Authentication:** bcrypt (password hashing)
- **ODM:** Mongoose

---

## Features

- User Registration with hashed passwords
- User Login with password verification
- MongoDB Atlas for cloud database storage

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/)
- A [MongoDB Atlas](https://www.mongodb.com/atlas) account

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/nimishoes.git
cd nimishoes
```

2. Install dependencies:

```bash
npm install
```express
'''bcrypt
'''nodemon
'''mongoose


3. Create a `.env` file in the root of your project and add your MongoDB connection string:

```dotenv
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.ujjqhej.mongodb.net/nimishoes
SESSION_SECRET=your_secret_key
```

4. Start the server:

```bash
node server.js
```

The app will run on `http://localhost:3000`


---

## Project Structure

```
nimishoes/
├── server.js          # Main server file
├── models/
│   └── User.js        # Mongoose User model
├── routes/
│   └── auth.js        # Authentication routes
├── .env               # Environment variables (not committed)
├── package.json
└── README.md
```

---

## Security Notes

- Passwords are hashed using **bcrypt** before being stored in the database
- Plain text passwords are never saved
- Environment variables are used to keep sensitive data out of the codebase

---

##
