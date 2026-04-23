# Lost & Found Item Management System

A modern, full-stack MERN application for managing lost and found items with a beautiful, animated UI.

## ✨ Features

- 🔐 Secure user authentication with JWT
- ➕ Add, view, update, and delete lost/found items
- 🔍 Search items by name
- 🎨 Modern, animated UI with gradient themes
- 📱 Fully responsive design
- 🔒 Protected routes with authentication middleware
- ⚡ Real-time form validation

## 🛠 Tech Stack

**Backend:**
- Node.js & Express.js
- MongoDB with Mongoose
- bcrypt (password hashing)
- jsonwebtoken (JWT authentication)
- CORS enabled

**Frontend:**
- React 18
- React Router v6
- Axios for API calls
- Modern CSS with animations
- Inter font family
- Gradient backgrounds

## 🚀 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables in `.env`:
```env
PORT=5000
MONGODB_URI=mongodb+srv://your-connection-string
JWT_SECRET=your_jwt_secret_key_here
```

4. Start the server:
```bash
npm start
```

Server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

Application will open at `http://localhost:3000`

## 📡 API Endpoints

### Authentication
- `POST /api/register` - Register new user
- `POST /api/login` - Login user

### Items (Protected Routes)
- `POST /api/items` - Add new item
- `GET /api/items` - Get all items
- `GET /api/items/:id` - Get item by ID
- `PUT /api/items/:id` - Update item
- `DELETE /api/items/:id` - Delete item
- `GET /api/items/search?name=xyz` - Search items

## 🎯 Usage

1. **Register**: Create a new account with name, email, and password
2. **Login**: Sign in with your credentials
3. **Dashboard**: 
   - Add lost or found items with details
   - View all items in a beautiful card layout
   - Search for specific items
   - Update or delete your own items
4. **Logout**: Securely logout when done

## 🔒 Security Features

- Password hashing with bcrypt (10 rounds)
- JWT token authentication (24h expiry)
- Protected API routes
- Authorization checks for update/delete operations
- CORS configuration
- Input validation
- Error handling for unauthorized access

## 🎨 UI Features

- Modern gradient backgrounds with animations
- Smooth transitions and hover effects
- Card-based item display
- Responsive design for all devices
- Loading states and error messages
- Animated form inputs
- Badge system for Lost/Found items
- Glassmorphism effects

## 📁 Project Structure

```
lost-found/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   └── Item.js
│   ├── routes/
│   │   ├── auth.js
│   │   └── items.js
│   ├── middleware/
│   │   └── auth.js
│   ├── .env
│   ├── .gitignore
│   ├── server.js
│   └── package.json
└── frontend/
    ├── public/
    │   ├── index.html
    │   ├── favicon.ico
    │   └── manifest.json
    ├── src/
    │   ├── api/
    │   │   └── axios.js
    │   ├── components/
    │   │   ├── Register.js
    │   │   ├── Login.js
    │   │   ├── Dashboard.js
    │   │   ├── Auth.css
    │   │   └── Dashboard.css
    │   ├── App.js
    │   └── index.js
    └── package.json
```

## 🌟 Key Highlights

- **Modern Design**: Inspired by contemporary web design trends
- **Smooth Animations**: Subtle animations enhance user experience
- **Type Safety**: Proper validation on both frontend and backend
- **Error Handling**: Comprehensive error messages
- **User Experience**: Intuitive interface with clear feedback

## 📝 License

This project is created for educational purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 👨‍💻 Author

Created as a MERN stack demonstration project.

---

**Note**: Make sure MongoDB is running before starting the backend server. Update the `.env` file with your actual MongoDB connection string and JWT secret.
