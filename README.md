# 🌸 Flow Rise - Dancer Yoga & Fitness Platform

A modern, full-stack web application for a premium yoga and fitness studio specializing in dancer-focused training, injury prevention, and personalized coaching.

## ✨ Features

### 🎯 Core Features
- **Hero Landing Page** - Stunning gradient design with call-to-action
- **Session Management** - Dancer Yoga, Injury Prevention, Strength Training, Advanced Conditioning
- **Expert Trainers** - Profiles of certified, internationally trained professionals
- **Smart Booking System** - Easy session reservation with trainer selection
- **Product Shop** - Curated fitness products and accessories
- **Blog Section** - Expert tips, nutrition advice, and training techniques
- **Testimonials & Reviews** - Client reviews with trainer recommendations
- **Trainer Recommendations** - Professional endorsements and feedback

### 💻 Technical Features
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Advanced CSS** - Gradients, animations, flexbox, grid layouts
- **Modern JavaScript** - ES6+, async/await, classes, functional programming
- **RESTful API** - Complete backend with Express.js
- **Form Validation** - Client-side and server-side validation
- **Shopping Cart** - Product management with localStorage
- **Rate Limiting** - API protection against abuse
- **Security** - CORS, Helmet, input sanitization
- **Performance** - Optimized animations, lazy loading, smooth scrolling

## 📁 Project Structure

```
flow-rise/
├── frontend/
│   ├── index.html              # Main HTML file
│   ├── css/
│   │   ├── styles.css          # Main stylesheets
│   │   └── responsive.css      # Mobile responsive styles
│   └── js/
│       └── main.js             # Advanced JavaScript functionality
│
├── backend/
│   ├── server.js               # Express.js server
│   ├── package.json            # Dependencies
│   ├── .env.example            # Environment variables template
│   └── routes/                 # API routes (expandable)
│
└── README.md                   # This file
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Modern web browser

### Frontend Setup

1. **Navigate to frontend folder:**
   ```bash
   cd frontend
   ```

2. **Open in browser:**
   - Simply open `index.html` in your web browser
   - Or use a local server (recommended):
     ```bash
     # If you have Python 3
     python -m http.server 3000
     
     # If you have Python 2
     python -m SimpleHTTPServer 3000
     
     # Using Node.js http-server
     npm install -g http-server
     http-server -p 3000
     ```

3. **Access the website:**
   - Open `http://localhost:3000` in your browser

### Backend Setup

1. **Navigate to backend folder:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment file:**
   ```bash
   cp .env.example .env
   ```

4. **Update .env file with your configuration:**
   ```
   NODE_ENV=development
   PORT=5000
   CLIENT_URL=http://localhost:3000
   ```

5. **Start the server:**
   ```bash
   # Development mode (with auto-reload)
   npm run dev
   
   # Production mode
   npm start
   ```

6. **Server running at:**
   - API Base URL: `http://localhost:5000`
   - API Documentation: `http://localhost:5000/api/health`

## 📡 API Endpoints

### Sessions
- `GET /api/sessions` - Get all sessions
- `GET /api/sessions/:id` - Get specific session

### Trainers
- `GET /api/trainers` - Get all trainers
- `GET /api/trainers/:id` - Get specific trainer

### Products
- `GET /api/products` - Get all products
- `GET /api/products?category=equipment` - Filter by category
- `GET /api/products/:id` - Get specific product

### Bookings
- `POST /api/bookings` - Create new booking
- `GET /api/bookings` - Get all bookings
- `GET /api/bookings/:id` - Get specific booking
- `PUT /api/bookings/:id` - Update booking
- `DELETE /api/bookings/:id` - Cancel booking

### Utilities
- `GET /api/health` - Health check
- `GET /api/search?q=query` - Search across content
- `POST /api/contact` - Submit contact form
- `POST /api/newsletter/subscribe` - Subscribe to newsletter

## 🎨 Design Highlights

### Color Scheme
- **Primary:** Purple (#8b5cf6)
- **Secondary:** Blue (#3b82f6)
- **Accent:** Pink (#ec4899)
- **Gradient:** Purple → Blue → Cyan

### Typography
- **Headings:** Bold, Modern Sans-serif
- **Body:** Clean, Readable Sans-serif
- **Font Sizes:** Responsive scaling

### Animations
- Fade-in on scroll
- Smooth transitions
- Hover effects
- Staggered animations

### Responsive Breakpoints
- **Desktop:** 1200px+
- **Tablet:** 768px - 1024px
- **Mobile:** Below 768px
- **Small Phones:** Below 480px

## 🔧 Customization

### Changing Colors
Edit `:root` variables in `css/styles.css`:
```css
:root {
    --primary-color: #8b5cf6;
    --secondary-color: #3b82f6;
    --accent-color: #ec4899;
}
```

### Adding Sessions
Edit `backend/server.js` in the `sessions` array:
```javascript
const sessions = [
    {
        id: 5,
        name: 'New Session',
        description: 'Description here',
        duration: 60,
        level: ['beginner'],
        price: 65
    }
];
```

### Adding Products
Edit `backend/server.js` in the `products` array:
```javascript
const products = [
    {
        id: 6,
        name: 'New Product',
        price: 99.99,
        description: 'Product description',
        category: 'equipment'
    }
];
```

### Adding Trainers
Edit `backend/server.js` in the `trainers` array:
```javascript
const trainers = [
    {
        id: 5,
        name: 'New Trainer',
        specialty: 'Specialty',
        experience: 10,
        rating: 4.8,
        image: '📱'
    }
];
```

## 📱 Browser Compatibility

- ✅ Chrome (Latest)
- ✅ Firefox (Latest)
- ✅ Safari (Latest)
- ✅ Edge (Latest)
- ✅ Mobile Browsers (iOS Safari, Chrome Mobile)

## 🔒 Security Features

- ✅ CORS Protection
- ✅ Helmet for HTTP headers
- ✅ Rate Limiting
- ✅ Input Validation
- ✅ XSS Prevention
- ✅ CSRF Protection (ready for implementation)
- ✅ Email Validation
- ✅ Phone Number Validation

## 📊 Performance Optimizations

- ✅ Responsive Images
- ✅ CSS Grid & Flexbox
- ✅ Smooth Scrolling
- ✅ Debounced Events
- ✅ Throttled Scroll
- ✅ Lazy Loading Ready
- ✅ Minified CSS/JS (production)
- ✅ Optimized Animations

## 🧪 Testing

### Frontend Testing
```bash
# Open browser console and check:
- Navigation functionality
- Booking form validation
- Product cart management
- Smooth scrolling
- Responsive design
```

### API Testing
```bash
# Use curl, Postman, or similar tool:
curl http://localhost:5000/api/health
curl http://localhost:5000/api/sessions
curl http://localhost:5000/api/trainers
```

## 📈 Future Enhancements

- [ ] User Authentication & Profiles
- [ ] Payment Gateway Integration (Stripe/PayPal)
- [ ] Email Notifications
- [ ] Admin Dashboard
- [ ] Real-time Availability Calendar
- [ ] Video Tutorials
- [ ] Progress Tracking
- [ ] Mobile App (React Native)
- [ ] AI-Powered Recommendations
- [ ] Virtual Classes Integration
- [ ] Social Media Integration
- [ ] Analytics Dashboard

## 🛠️ Development Workflow

### Frontend Development
1. Edit HTML in `frontend/index.html`
2. Update styles in `frontend/css/styles.css`
3. Add functionality in `frontend/js/main.js`
4. Test in browser (refresh to see changes)

### Backend Development
1. Edit API endpoints in `backend/server.js`
2. Run with `npm run dev` for auto-reload
3. Test endpoints using Postman or curl
4. Monitor console for logs

### Deployment Preparation
1. Update `.env` with production values
2. Set `NODE_ENV=production`
3. Build static assets if using build tools
4. Deploy to hosting platform

## 📝 Environment Variables

Detailed configuration in `.env.example`. Key variables:

```
NODE_ENV=development|production
PORT=5000
CLIENT_URL=http://localhost:3000
MONGODB_URI=your-mongodb-connection
SMTP_USER=your-email
SMTP_PASSWORD=your-password
JWT_SECRET=your-secret-key
STRIPE_API_KEY=your-stripe-key
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 📞 Support & Contact

- **Website:** www.flowrise.com (Coming Soon)
- **Email:** info@flowrise.com
- **Phone:** +1 (555) 123-4567
- **Address:** 123 Wellness Avenue, Fitness City

## 🙏 Acknowledgments

- Designed with ❤️ for dancers and fitness enthusiasts
- Inspired by modern yoga and fitness platforms
- Built with love for wellness and personal growth

---

**Version:** 1.0.0  
**Last Updated:** 2024  
**Status:** Production Ready ✅

🌸 **Flow Rise - Live a Stress-Free Life** 🌸
