# ToyTopia - Local Kids Toy Store Platform

A vibrant and playful online marketplace for kids' toys, encouraging families to discover and support local toy sellers.

## 🌟 Live Demo

[View Live Demo](https://toytopia-demo.netlify.app) (Deploy to see the live URL)

## 🚀 Key Features

### 🏠 Home Page
- **Hero Slider**: Interactive slider showcasing featured toys with Swiper.js
- **Popular Toys Section**: Grid layout displaying 6+ popular toys with ratings and pricing
- **Features Section**: Highlighting free shipping, safety, and quality guarantees
- **Newsletter Signup**: Email subscription for updates and offers

### 🔐 Authentication System
- **Email/Password Registration**: Secure user registration with password validation
- **Google OAuth**: One-click Google authentication
- **Password Reset**: Forgot password functionality with email reset
- **Profile Management**: Users can update their display name and photo URL
- **Protected Routes**: Secure access to toy details and profile pages

### 🧸 Toy Details (Protected Route)
- **Comprehensive Toy Information**: Complete toy details including seller information
- **Try Now Form**: Contact form for toy trial requests
- **Interactive Elements**: Add to wishlist and cart buttons
- **Responsive Design**: Optimized for all device sizes

### 👤 User Profile (Protected Route)
- **Profile Information**: Display user details and account stats
- **Profile Editing**: Update display name and photo URL using Firebase
- **Account Statistics**: Track user engagement metrics

### 📱 Responsive Design
- **Mobile-First**: Fully responsive across mobile, tablet, and desktop
- **Modern UI**: Clean, vibrant design with gradient backgrounds
- **Interactive Elements**: Hover effects and smooth transitions
- **Accessibility**: Proper ARIA labels and keyboard navigation

### 🎨 Additional Features
- **404 Page**: Custom not found page with helpful navigation
- **About Page**: Company information and mission statement
- **Dynamic Titles**: Page-specific titles for better SEO
- **Loading States**: Smooth loading indicators throughout the app
- **Toast Notifications**: User feedback for all actions

## 🛠️ Technology Stack

### Frontend
- **React 19** - Modern React with hooks
- **Vite** - Fast build tool and development server
- **React Router DOM** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **DaisyUI** - Component library for Tailwind
- **AOS (Animate On Scroll)** - Scroll animations
- **Swiper.js** - Touch slider component
- **Lucide React** - Beautiful icon library

### Backend & Services
- **Firebase Authentication** - User authentication and management
- **Firebase Firestore** - Database (configured but not actively used)
- **React Hot Toast** - Toast notifications
- **SweetAlert2** - Beautiful alert dialogs

### Development Tools
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Autoprefixer** - CSS vendor prefixing

## 📦 NPM Packages Used

```json
{
  "dependencies": {
    "react": "^19.1.1",
    "react-dom": "^19.1.1",
    "react-router-dom": "^7.9.4",
    "firebase": "^12.4.0",
    "swiper": "^12.0.3",
    "sweetalert2": "^11.26.3",
    "aos": "^2.3.4",
    "react-hot-toast": "^2.6.0",
    "lucide-react": "^0.546.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^5.0.4",
    "vite": "^7.1.7",
    "tailwindcss": "^3.4.0",
    "postcss": "^8.5.6",
    "autoprefixer": "^10.4.21",
    "daisyui": "^5.3.8"
  }
}
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Firebase project

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Toytopia
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up Firebase**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
   - Enable Authentication and Firestore
   - Copy your Firebase configuration

4. **Environment Variables**
   Create a `.env` file in the root directory:
   ```env
   VITE_FIREBASE_API_KEY=your_api_key_here
   VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

6. **Build for production**
   ```bash
   npm run build
   ```

## 🔧 Firebase Configuration

### Authentication Setup
1. Go to Firebase Console > Authentication
2. Enable Email/Password authentication
3. Enable Google authentication
4. Add your domain to authorized domains

### Security Rules
```javascript
// Firestore rules (if using database)
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```

## 📱 Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

## 🎨 Design System

### Colors
- **Primary**: Pink (#ef4444) to Blue (#0ea5e9) gradient
- **Secondary**: Various shades of pink and blue
- **Neutral**: Gray scale for text and backgrounds

### Typography
- **Font Family**: Inter, system fonts
- **Headings**: Bold, various sizes
- **Body**: Regular weight, readable sizes

## 🚀 Deployment

### Netlify (Recommended)
1. Build the project: `npm run build`
2. Deploy the `dist` folder to Netlify
3. Add environment variables in Netlify dashboard
4. Configure redirects for SPA routing

### Vercel
1. Connect your GitHub repository
2. Add environment variables
3. Deploy automatically on push

## 🔒 Security Features

- **Environment Variables**: All sensitive data stored in environment variables
- **Protected Routes**: Authentication required for sensitive pages
- **Input Validation**: Form validation on client and server side
- **Secure Authentication**: Firebase Auth with proper error handling

## 📊 Performance Optimizations

- **Code Splitting**: Lazy loading of components
- **Image Optimization**: Responsive images with proper sizing
- **Bundle Optimization**: Vite's built-in optimizations
- **Caching**: Proper cache headers for static assets

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support, email info@toytopia.com or create an issue in the repository.

---

**ToyTopia** - Bringing joy to children's lives, one toy at a time! 🧸✨
