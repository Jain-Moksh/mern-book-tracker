# Book Tracker

A full-stack web application built with the MERN stack that helps users manage their personal book collection, track reading progress, and organize books efficiently.

## Features

- Add, edit, and delete books from your collection
- Track reading status (To Read, Reading, Completed)
- Rate books and add personal notes
- Search and filter books by title, author, or genre
- Responsive design for mobile and desktop
- Clean and intuitive user interface

## Tech Stack

**Frontend:**

- React.js - UI library
- CSS3 - Styling
- Axios - HTTP client

**Backend:**

- Node.js - Runtime environment
- Express.js - Web framework
- MongoDB - NoSQL database
- Mongoose - ODM for MongoDB

## Prerequisites

Before running this project, make sure you have:

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas account)
- npm or yarn package manager

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/contrifest/book-tracker.git
cd book-tracker
```

### 2. Install Backend Dependencies

```shellscript
cd server
npm install
```

### 3. Install Frontend Dependencies

```shellscript
cd ../client
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the `server` directory:

```plaintext
PORT=5000
MONGODB_URI=mongodb://localhost:27017/booktracker
NODE_ENV=development
```

For MongoDB Atlas, use your connection string:

```plaintext
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/booktracker
```

## Running the Application

### Start Backend Server

```shellscript
cd server
npm start
```

The server will run on `http://localhost:5000`

### Start Frontend Development Server

```shellscript
cd client
npm start
```

The React app will run on `http://localhost:3000`

## Project Structure

```plaintext
App/
├── src/                 # React frontend
│   ├── App.tsx
│   └── main.tsx
│    -package.json
│
├── server/                # Node.js backend
│   ├── models/           # Mongoose models
│   ├── routes/           # API routes
│   ├── server.js         # Entry point
│   └── package.json
│
└── README.md
```
