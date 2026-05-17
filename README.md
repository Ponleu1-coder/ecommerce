# Full-Stack Modern eCommerce Website

A complete, production-ready eCommerce platform built with modern web technologies.

## 🚀 Tech Stack

### Frontend
- **React.js** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client
- **Context API** - State management
- **React Router** - Client-side routing

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **JWT** - Authentication
- **Stripe** - Payment processing
- **Mongoose** - MongoDB ODM

## ✨ Features

### 1. User Authentication
- User registration with email validation
- Secure login with JWT tokens
- Logout functionality
- User profile management
- Password reset

### 2. Product Management
- Browse all products
- View detailed product information
- Search products by name
- Filter by category
- Sort by price (low to high, high to low)
- Product ratings and reviews

### 3. Shopping Cart
- Add products to cart
- Remove products from cart
- Update product quantities
- Persistent cart (localStorage)
- Cart total calculation

### 4. Checkout & Payment
- Shipping information form
- Stripe payment integration
- Order confirmation
- Order history

### 5. Admin Dashboard
- Add new products
- Edit existing products
- Delete products
- View all orders
- Manage users
- Dashboard analytics

### 6. Extra Features
- Fully responsive design (mobile, tablet, desktop)
- Dark mode toggle
- Loading spinners
- Comprehensive error handling
- Toast notifications
- Product image uploads
- Wishlist functionality

## 📁 Project Structure

```
ecommerce/
├── client/                 # Frontend application
│   ├── public/
│   ├── src/
│   │   ├── assets/        # Images, fonts, etc.
│   │   ├── components/    # Reusable components
│   │   │   ├── common/    # Header, Footer, Navbar
│   │   │   ├── product/   # Product components
│   │   │   ├── cart/      # Cart components
│   │   │   └── layout/    # Layout wrappers
│   │   ├── pages/         # Page components
│   │   │   ├── Home/
│   │   │   ├── Product/
│   │   │   ├── Cart/
│   │   │   ├── Checkout/
│   │   │   ├── Auth/
│   │   │   └── Admin/
│   │   ├── context/       # Context API setup
│   │   ├── hooks/         # Custom hooks
│   │   ├── services/      # API services
│   │   ├── utils/         # Utility functions
│   │   ├── routes/        # Route definitions
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── server/                # Backend application
│   ├── config/            # Configuration files
│   ├── controllers/       # Route controllers
│   ├── middleware/        # Custom middleware
│   ├── models/            # MongoDB schemas
│   ├── routes/            # API routes
│   ├── utils/             # Utility functions
│   ├── server.js          # Entry point
│   └── package.json
│
├── .env.example           # Environment variables example
├── .gitignore
├── package.json           # Root package.json
└── README.md
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or Atlas)
- Stripe account for payment processing

### 1. Clone the Repository
```bash
git clone https://github.com/Ponleu1-coder/ecommerce.git
cd ecommerce
```

### 2. Environment Setup
```bash
cp .env.example .env
```

Update the `.env` file with your configuration:
```env
# Frontend
VITE_API_URL=http://localhost:5000/api
VITE_STRIPE_PUBLIC_KEY=your_stripe_public_key

# Backend
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_secret_key_here
STRIPE_SECRET_KEY=your_stripe_secret_key
NODE_ENV=development
```

### 3. Install Dependencies
```bash
# Install all dependencies (root, client, and server)
npm run install:all
```

### 4. Start MongoDB
```bash
# If using local MongoDB
mongod

# Or use MongoDB Atlas (cloud)
# Update MONGODB_URI in .env
```

### 5. Run the Application

**Option A: Run both frontend and backend concurrently**
```bash
npm run dev
```

**Option B: Run separately**
```bash
# Terminal 1 - Backend
npm run server:dev

# Terminal 2 - Frontend
npm run client:dev
```

### 6. Access the Application
- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000/api`

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/profile` - Get user profile (Protected)

### Product Endpoints
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product details
- `POST /api/products` - Create product (Admin)
- `PUT /api/products/:id` - Update product (Admin)
- `DELETE /api/products/:id` - Delete product (Admin)

### Cart Endpoints
- `GET /api/cart` - Get user cart
- `POST /api/cart` - Add to cart
- `PUT /api/cart/:itemId` - Update cart item
- `DELETE /api/cart/:itemId` - Remove from cart

### Order Endpoints
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get order details

### Payment Endpoints
- `POST /api/payment/create-payment-intent` - Create Stripe payment intent

## 🔒 Security Features

- JWT token-based authentication
- Password hashing with bcryptjs
- Protected API routes with middleware
- CORS configuration
- Input validation and sanitization
- Rate limiting (optional)
- HTTP headers security

## 📦 Key Dependencies

### Client
```json
{
  "react": "^18.0.0",
  "react-dom": "^18.0.0",
  "react-router-dom": "^6.0.0",
  "axios": "^1.4.0",
  "tailwindcss": "^3.0.0",
  "vite": "^4.0.0"
}
```

### Server
```json
{
  "express": "^4.18.0",
  "mongoose": "^7.0.0",
  "jsonwebtoken": "^9.0.0",
  "bcryptjs": "^2.4.3",
  "stripe": "^12.0.0",
  "dotenv": "^16.0.0"
}
```

## 🚀 Deployment

### Frontend Deployment (Vercel/Netlify)
```bash
npm run client:build
# Deploy the dist folder
```

### Backend Deployment (Heroku/Railway/Render)
1. Create a production MongoDB Atlas cluster
2. Set environment variables on your hosting platform
3. Deploy the server folder

## 📝 Development Guidelines

1. **Code Style**: Follow ESLint and Prettier configuration
2. **Components**: Keep components small and reusable
3. **State Management**: Use Context API for global state
4. **Error Handling**: Always handle errors gracefully
5. **Testing**: Add unit tests for critical functions
6. **Comments**: Add comments for complex logic

## 🤝 Contributing

1. Create a feature branch (`git checkout -b feature/amazing-feature`)
2. Commit your changes (`git commit -m 'Add amazing feature'`)
3. Push to the branch (`git push origin feature/amazing-feature`)
4. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

Ponleu1-coder

## 🆘 Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Check MONGODB_URI in .env
- Verify database credentials

### Port Already in Use
```bash
# Change PORT in .env
PORT=5001
```

### Module Not Found
```bash
# Reinstall dependencies
rm -rf node_modules
npm install
```

## 📞 Support

For issues and questions, please open an issue on GitHub.

---

**Happy Coding! 🎉**
