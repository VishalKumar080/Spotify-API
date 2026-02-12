# Spotify API - Backend Practice Project

A Node.js/Express-based REST API project designed for practicing backend development skills. This project implements a music streaming platform API with user authentication, music uploads, and album management features.

## 📋 Project Overview

This is a complete backend application built with Express.js and MongoDB, focusing on core backend concepts including:

- User authentication and authorization
- JWT token-based security
- File upload handling
- Database modeling and operations
- RESTful API design patterns
- Middleware implementation
- Password hashing and encryption

## 🛠 Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js (v5.1.0)
- **Database**: MongoDB with Mongoose (v8.18.3)
- **Authentication**: JWT (jsonwebtoken) & bcryptjs
- **File Upload**: Multer (v2.0.2)
- **Development**: Nodemon
- **Other**: Cookie Parser, ImageKit

## 📦 Dependencies

```json
{
  "@imagekit/nodejs": "^7.1.0",
  "bcryptjs": "^3.0.2",
  "cookie-parser": "^1.4.7",
  "dotenv": "^17.2.3",
  "express": "^5.1.0",
  "jsonwebtoken": "^9.0.2",
  "mongoose": "^8.18.3",
  "multer": "^2.0.2"
}
```

## 🏗 Project Structure

```
Spotify-API/
├── server.js                 # Entry point
├── package.json              # Project configuration
├── .env.example              # Environment variables template
└── src/
    ├── app.js                # Express app setup
    ├── controllers/          # Business logic layer
    │   ├── auth.controller.js
    │   └── music.controller.js
    ├── routes/               # API endpoints
    │   ├── auth.routes.js
    │   └── music.routes.js
    ├── models/               # Database schemas
    │   ├── user.model.js
    │   ├── music.model.js
    │   └── album.model.js
    ├── middlewares/          # Custom middleware
    │   └── auth.middleware.js
    ├── services/             # Utility functions
    │   └── storage.service.js
    └── db/                   # Database configuration
        └── db.js
```

## 🔌 API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|----------------|
| POST | `/api/auth/register` | Register a new user | ❌ No |
| POST | `/api/auth/login` | Login user and get JWT token | ❌ No |
| POST | `/api/auth/logout` | Logout user | ✅ Yes |

### Music Routes (`/api/music`)

| Method | Endpoint | Description | Auth Required | Role Required |
|--------|----------|-------------|----------------|---------------|
| POST | `/api/music/upload` | Upload music file | ✅ Yes | Artist |
| POST | `/api/music/album` | Create new album | ✅ Yes | Artist |
| GET | `/api/music` | Get all music tracks | ✅ Yes | User |
| GET | `/api/music/albums` | Get all albums | ✅ Yes | User |
| GET | `/api/music/albums/:albumId` | Get album by ID | ✅ Yes | User |

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB instance (local or cloud)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Spotify-API
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Configure your `.env` file with:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/spotify-api
   JWT_SECRET=your_jwt_secret_key_here
   IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
   IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
   IMAGEKIT_URL=your_imagekit_url
   ```

4. **Start the server**
   ```bash
   # Development mode with hot reload
   npm run dev
   
   # Production mode
   npm start
   ```

The server will start on `http://localhost:5000`

## 🔐 Authentication

This project uses JWT (JSON Web Tokens) for authentication:

- Users register and receive a JWT token upon login
- Token is sent in request headers: `Authorization: Bearer <token>`
- Token is also stored in HTTP-only cookies for additional security
- Different user roles (User, Artist) have different access levels

## 📝 Usage Examples

### Register a New User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"securepassword","role":"user"}'
```

### Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"securepassword"}'
```

### Upload Music (Artist Only)
```bash
curl -X POST http://localhost:5000/api/music/upload \
  -H "Authorization: Bearer <your_jwt_token>" \
  -F "music=@/path/to/song.mp3"
```

### Get All Music
```bash
curl -X GET http://localhost:5000/api/music \
  -H "Authorization: Bearer <your_jwt_token>"
```

## 🎓 Learning Concepts

This project covers essential backend development skills:

- **Authentication & Authorization**: JWT tokens and role-based access control
- **Database Design**: Mongoose schemas and model relationships
- **File Handling**: Multer for file uploads and storage
- **Security**: Password hashing with bcryptjs
- **Middleware**: Custom middleware for authentication checks
- **API Design**: RESTful endpoint structure
- **Error Handling**: Request validation and error responses
- **Environment Management**: Dotenv for configuration

## 🔧 Development

### Available Scripts

```bash
# Run development server with auto-reload
npm run dev

# Start production server
npm start

# Run tests (to be implemented)
npm test
```

### Code Organization

- **Controllers**: Handle request/response logic
- **Routes**: Define API endpoints
- **Models**: Define database schemas
- **Middlewares**: Process requests before controllers
- **Services**: Reusable business logic functions

## 🤝 Best Practices Implemented

- ✅ Separation of concerns (controllers, services, models)
- ✅ Environment variable management
- ✅ Password encryption
- ✅ JWT-based authentication
- ✅ Middleware for route protection
- ✅ RESTful API conventions
- ✅ Error handling structure

## 🐛 Common Issues & Solutions

**Issue**: MongoDB connection fails
- **Solution**: Ensure MongoDB is running and `MONGODB_URI` is correctly set in `.env`

**Issue**: JWT token validation fails
- **Solution**: Check that `JWT_SECRET` is set consistently and tokens aren't expired

**Issue**: File uploads not working
- **Solution**: Verify multer configuration and ensure proper file size limits

## 📚 Resources

- [Express.js Documentation](https://expressjs.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [JWT Best Practices](https://tools.ietf.org/html/rfc7519)
- [RESTful API Design Guide](https://restfulapi.net/)

## 📄 License

ISC License - Feel free to use this project for learning purposes.

## 💡 Next Steps for Enhancement

- Add input validation using libraries like Joi or Yup
- Implement error handling middleware
- Add logging system (Winston/Morgan)
- Create unit and integration tests
- Add rate limiting
- Implement pagination for list endpoints
- Add search and filter functionality
- Set up CI/CD pipeline
- Add API documentation with Swagger/OpenAPI

## 🙋 Questions & Support

For questions about backend concepts and API implementation, refer to the code comments and project structure. This is a learning project designed to strengthen your backend development skills.

---

**Happy Coding! 🚀**
