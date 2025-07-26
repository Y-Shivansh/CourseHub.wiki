# 📚 CourseHub Wiki

Welcome to the CourseHub Wiki! This comprehensive guide will help you understand, set up, and contribute to the CourseHub learning management system.

## 📋 Table of Contents

1. [Quick Start Guide](#quick-start-guide)
2. [Architecture Overview](#architecture-overview)
3. [API Documentation](#api-documentation)
4. [Database Schema](#database-schema)
5. [Authentication System](#authentication-system)
6. [AI Chatbot Integration](#ai-chatbot-integration)
7. [Payment Integration](#payment-integration)
8. [Deployment Guide](#deployment-guide)
9. [Troubleshooting](#troubleshooting)
10. [Contributing Guidelines](#contributing-guidelines)
11. [FAQ](#faq)

---

## 🚀 Quick Start Guide

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/Y-Shivansh/CourseHub.git
cd CourseHub
```

### 2. Backend Setup
```bash
cd server
npm install

# Create .env file
cp .env.example .env
# Edit .env with your credentials
```

### 3. Frontend Setup
```bash
cd ../client
npm install

# Create .env file
cp .env.example .env
# Edit .env with your credentials
```

### 4. Start Development Servers
```bash
# Terminal 1 - Backend
cd server
npm run dev

# Terminal 2 - Frontend
cd client
npm run dev
```

### 5. Access the Application
- Frontend: http://localhost:5173
- Backend API: http://localhost:3000
- API Health Check: http://localhost:3000/health

---

## 🏗 Architecture Overview

### Frontend Architecture
```
client/
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/         # Route components
│   ├── services/      # API calls and external services
│   ├── context/       # React Context providers
│   ├── hooks/         # Custom React hooks
│   ├── utils/         # Utility functions
│   └── assets/        # Static files
```

### Backend Architecture
```
server/
├── src/
│   ├── controllers/   # Request handlers
│   ├── models/        # Database schemas
│   ├── routes/        # API route definitions
│   ├── middlewares/   # Custom middleware
│   ├── services/      # Business logic
│   ├── utils/         # Helper functions
│   └── config/        # Configuration files
```

### Technology Stack
- **Frontend**: React 19, Vite, Tailwind CSS 4
- **Backend**: Node.js, Express.js, MongoDB
- **AI**: Google Gemini AI
- **Payment**: Razorpay
- **Storage**: Cloudinary
- **Authentication**: JWT, Auth0

---

## 📚 API Documentation

### Base URL
```
http://localhost:3000/api/v1
```

### Authentication Endpoints

#### Register User
```http
POST /user/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "1234567890",
  "role": "student"
}
```

#### Login User
```http
POST /user/signin
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User
```http
GET /user/me
Authorization: Bearer <jwt_token>
```

### Course Endpoints

#### Get All Courses
```http
GET /course/all
```

#### Get Course by ID
```http
GET /course/:id
```

#### Create Course (Teacher Only)
```http
POST /course/create
Authorization: Bearer <jwt_token>
Content-Type: multipart/form-data

{
  "name": "React Fundamentals",
  "price": "999",
  "duration": "8 weeks",
  "description": "Learn React from scratch...",
  "category": "Frontend Development",
  "thumbnail": <file>
}
```

### Payment Endpoints

#### Create Order
```http
POST /payment/create-order
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "courseId": "course_id_here"
}
```

#### Verify Payment
```http
POST /payment/verify-payment
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "courseId": "course_id_here",
  "paymentId": "pay_xxx",
  "signature": "razorpay_signature"
}
```

### AI Chatbot Endpoints

#### Chat with AI Assistant
```http
POST /ai/chat
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "userInput": "What is React?",
  "courseId": "course_id_here"
}
```

---

## 🗄 Database Schema

### User Model
```javascript
{
  _id: ObjectId,
  name: String (required),
  email: String (required, unique),
  password: String (hashed, required),
  phone: String (required, unique),
  role: String (enum: ['student', 'teacher'], required),
  profile: String (Cloudinary URL),
  bio: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Course Model
```javascript
{
  _id: ObjectId,
  name: String (required),
  duration: String (required),
  description: String (required, min: 30),
  price: String (required),
  category: String (enum: [...], required),
  thumbnail: String (Cloudinary URL),
  createdBy: ObjectId (ref: 'User'),
  enrolledStudents: [ObjectId] (ref: 'User'),
  createdAt: Date,
  updatedAt: Date
}
```

### Payment Model
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: 'User'),
  course: ObjectId (ref: 'Course'),
  amount: Number,
  currency: String,
  paymentId: String,
  orderId: String,
  status: String (enum: ['pending', 'completed', 'failed']),
  createdAt: Date
}
```

### Chat Message Model
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: 'User'),
  course: ObjectId (ref: 'Course'),
  message: String (required),
  role: String (enum: ['user', 'ai'], required),
  createdAt: Date (expires: 30 days)
}
```

---

## 🔐 Authentication System

### JWT Token Structure
```javascript
{
  userId: "user_id_here",
  role: "student|teacher",
  iat: timestamp,
  exp: timestamp
}
```

### Role-Based Access Control
- **Student Routes**: `/dashboard-student/*`, `/my-enrolled-courses/*`
- **Teacher Routes**: `/dashboard-teacher/*`, `/create-course`, `/my-courses/*`
- **Public Routes**: `/`, `/course/:id`

### Token Management
- Tokens are stored in localStorage
- Automatic role detection from token
- Token expiration handling
- Secure logout with token cleanup

### OAuth Integration (Auth0)
- Google and GitHub login support
- Automatic role selection after OAuth
- Profile synchronization

---

## 🤖 AI Chatbot Integration

### Google Gemini AI Setup
1. Get API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Add to environment variables: `GEMINI_API_KEY=your_key_here`
3. The chatbot uses `gemini-1.5-flash` model

### Chatbot Features
- **Course Context Awareness**: Understands specific course content
- **Conversation Memory**: Remembers previous 6 messages
- **Smart Responses**: Course-specific explanations with emojis
- **Auto-cleanup**: Messages expire after 30 days
- **Error Handling**: Retry mechanism for API failures

### Chatbot Flow
1. User sends message with course context
2. System retrieves course details and previous messages
3. Constructs intelligent prompt with context
4. Calls Gemini AI with retry mechanism
5. Saves conversation to database
6. Returns response to user

### Example Chatbot Prompt
```
You are a course assistant helping with "React Fundamentals",
taught by John Doe.
The Description of course is Learn React from scratch...

Here is the previous conversation:
User: Hello
AI: Hi there! How can I help you with React Fundamentals?

Now, user John asked:
"What is JSX?"

Please reply with a clear, short, and friendly explanation...
```

---

## 💳 Payment Integration

### Razorpay Setup
1. Create account at [Razorpay](https://razorpay.com)
2. Get API keys from dashboard
3. Add to environment variables:
   ```
   RAZORPAY_KEY_ID=your_key_id
   RAZORPAY_KEY_SECRET=your_key_secret
   ```

### Payment Flow
1. **Order Creation**: Student initiates enrollment
2. **Payment Gateway**: Redirect to Razorpay
3. **Payment Processing**: User completes payment
4. **Verification**: Backend verifies payment signature
5. **Enrollment**: Student automatically enrolled in course

### Security Features
- Payment signature verification
- Unique receipt IDs with nanoid
- Database logging of all transactions
- Automatic enrollment upon successful payment

---

## 🚀 Deployment Guide

### Frontend Deployment (Vercel)
1. Connect GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Backend Deployment (Railway/Render)
1. Connect GitHub repository
2. Set environment variables
3. Configure build command: `npm install && npm start`
4. Set start command: `npm start`

### Environment Variables Checklist
```bash
# Backend (.env)
MONGODB_URI=mongodb://...
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
RAZORPAY_KEY_ID=your_key_id
RAZORPAY_KEY_SECRET=your_key_secret
GEMINI_API_KEY=your_gemini_key
EMAIL_USER=your_email
EMAIL_PASS=your_app_password

# Frontend (.env)
VITE_API_BASE_URL=https://your-backend-url.com/api/v1
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
VITE_AUTH0_DOMAIN=your_auth0_domain
VITE_AUTH0_CLIENT_ID=your_auth0_client_id
```

### Production Checklist
- [ ] Environment variables configured
- [ ] Database connection established
- [ ] CORS settings updated for production domains
- [ ] SSL certificates configured
- [ ] Error logging and monitoring set up
- [ ] Performance optimization applied

---

## 🔧 Troubleshooting

### Common Issues

#### 1. MongoDB Connection Error
```bash
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution**: 
- Check if MongoDB is running
- Verify connection string in .env
- Ensure network access for Atlas

#### 2. JWT Token Issues
```bash
Error: jwt malformed
```
**Solution**:
- Clear localStorage and re-login
- Check JWT_SECRET in environment
- Verify token expiration

#### 3. Cloudinary Upload Failures
```bash
Error: Invalid API key
```
**Solution**:
- Verify Cloudinary credentials
- Check API key permissions
- Ensure cloud name is correct

#### 4. Razorpay Payment Issues
```bash
Error: Invalid signature
```
**Solution**:
- Verify Razorpay keys
- Check webhook configuration
- Ensure proper signature verification

#### 5. AI Chatbot Not Responding
```bash
Error: AI is currently overloaded
```
**Solution**:
- Check Gemini API key
- Verify API quota limits
- Check network connectivity

### Debug Mode
Enable debug logging:
```javascript
// Backend
console.log('Debug:', process.env.NODE_ENV === 'development');

// Frontend
console.log('Debug:', import.meta.env.DEV);
```

### Performance Issues
1. **Slow Loading**: Check image optimization
2. **API Timeouts**: Increase timeout limits
3. **Memory Leaks**: Monitor component unmounting
4. **Database Queries**: Add proper indexing

---

## 🤝 Contributing Guidelines

### Development Setup
1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Follow coding standards
4. Add tests for new features
5. Update documentation
6. Submit pull request

### Code Standards
- Use meaningful variable names
- Add comments for complex logic
- Follow ESLint configuration
- Use TypeScript for new features (optional)
- Write unit tests for utilities

### Commit Message Format
```
type(scope): description

feat(auth): add OAuth login support
fix(chatbot): resolve API timeout issues
docs(readme): update installation guide
style(ui): improve button component styling
refactor(api): optimize database queries
test(utils): add unit tests for helpers
```

### Pull Request Checklist
- [ ] Code follows project standards
- [ ] Tests pass successfully
- [ ] Documentation updated
- [ ] No console errors
- [ ] Responsive design tested
- [ ] Cross-browser compatibility checked

---

## ❓ FAQ

### General Questions

**Q: What is CourseHub?**
A: CourseHub is a full-stack learning management system that enables teachers to create courses and students to enroll and learn with AI assistance.

**Q: Is CourseHub free to use?**
A: CourseHub is open-source and free to use. However, you'll need to set up your own third-party services (MongoDB, Cloudinary, Razorpay, etc.).

**Q: Can I use CourseHub for commercial purposes?**
A: Yes, CourseHub is licensed under MIT License, which allows commercial use.

### Technical Questions

**Q: What database does CourseHub use?**
A: CourseHub uses MongoDB with Mongoose ODM for data management.

**Q: How does the AI chatbot work?**
A: The chatbot uses Google Gemini AI to provide course-specific assistance. It maintains conversation context and course information.

**Q: Is the payment system secure?**
A: Yes, CourseHub uses Razorpay with proper signature verification and secure payment processing.

**Q: Can I customize the UI?**
A: Yes, CourseHub uses Tailwind CSS which makes it easy to customize the design system.

### Setup Questions

**Q: How long does setup take?**
A: Initial setup takes about 15-30 minutes depending on your experience level.

**Q: Do I need coding experience?**
A: Basic knowledge of Node.js and React is helpful, but the setup guide is beginner-friendly.

**Q: Can I deploy without a domain?**
A: Yes, you can use free hosting services like Vercel and Railway with their provided URLs.

### Feature Questions

**Q: Can I add video lectures?**
A: Video upload is planned for future releases. Currently, you can add video links.

**Q: Does CourseHub support multiple languages?**
A: Currently, CourseHub is in English, but the codebase supports internationalization.

**Q: Can students download course materials?**
A: This feature is planned for future releases.

**Q: Is there a mobile app?**
A: A mobile app is planned for future releases. The web app is mobile-responsive.

### Support Questions

**Q: Where can I get help?**
A: You can open issues on GitHub, check the troubleshooting section, or contact the maintainer.

**Q: How often is CourseHub updated?**
A: CourseHub is actively maintained with regular updates and new features.

**Q: Can I contribute to CourseHub?**
A: Yes! Contributions are welcome. Please read the contributing guidelines.

---

## 📞 Support & Contact

- **GitHub Issues**: [Create an issue](https://github.com/Y-Shivansh/CourseHub/issues)
- **Email**: sharma.shivansh1305@gmail.com
- **LinkedIn**: [Shivansh Sharma](https://www.linkedin.com/in/shivansh-sharma-73270724b/)
- **Documentation**: [README.md](README.md)

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**⭐ Star this repository if you find it helpful!**

**🚀 Happy coding with CourseHub!**