# 🍔 FoodZy – Full Stack Food Application

**FoodZy – Good Food. Good Mood.**

FoodZy is a full-stack food application built using the MERN stack. It provides users with a modern platform to explore food items, view delicious food images, discover new dishes through short food videos, and enjoy an engaging food experience.

## 🚀 Features

### 👤 User Authentication
- User Registration
- User Login
- Secure Password Hashing using bcrypt
- JWT-based Authentication
- Cookie-based Token Management

### 🍕 Food Discovery
- Browse Food Items
- Explore Different Food Categories
- View Food Details
- Discover New Dishes
- Search and Explore Food Items

### 🖼️ Food Images & Gallery
- Display Food Images
- Attractive Food Gallery
- Upload Food Images
- Store and Retrieve Image URLs
- Image Management using ImageKit (if integrated)

### 🎬 Food Reels
- Watch Short Food Videos
- Vertical Scrolling Reels Experience
- Discover New Dishes Through Videos
- Explore Trending Food Content
- Interactive Food Video Experience

### ⚙️ Backend & API
- RESTful API Development
- Express.js Routing
- Controller-based Architecture
- MongoDB Database Integration
- Mongoose Models
- Frontend-Backend Communication using Axios

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Axios
- React Router

### Backend
- Node.js
- Express.js
- REST APIs
- JWT Authentication
- bcryptjs
- Cookie Parser

### Database
- MongoDB
- Mongoose
- MongoDB Atlas

### Media Management
- ImageKit (if integrated)

### Development Tools
- Visual Studio Code
- Git & GitHub
- Postman
- MongoDB Compass

## 📁 Project Structure

```text
FoodZy/
│
├── Frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── Backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   └── db/
│   │
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### 1. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the Backend folder:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start the backend server:

```bash
npm run dev
```

### 2. Frontend Setup

Open another terminal:

```bash
cd Frontend
npm install
npm run dev
```

## 🔐 Environment Variables

The application uses environment variables to store sensitive information.

Required variables:
- `PORT` – Backend server port
- `MONGO_URI` – MongoDB connection string
- `JWT_SECRET` – Secret key for JWT authentication

**Important:** Never upload your `.env` file or expose database credentials and secret keys on GitHub.

## 🎯 Project Vision

FoodZy aims to bring food discovery, food images, and short food-video experiences together in one platform.

The goal is to make exploring food more interactive, engaging, and enjoyable.

## 🔮 Future Enhancements
- Online Payment Integration
- AI-Based Food Recommendations
- User Reviews and Ratings
- Personalized Food Feed
- Advanced Search and Filters
- Order Tracking
- Enhanced Food Reels Experience

---

⭐ If you like this project, don't forget to star the repository!

**FoodZy – Good Food. Good Mood.**
