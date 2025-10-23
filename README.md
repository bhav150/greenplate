# 🌱 GreenPlate - Vegan Meal Planner

> Your personalized vegan meal planning companion with 7-day meal plans, delicious recipes, and health tips

## 📋 Project Overview

**GreenPlate** is a comprehensive Progressive Web Application (PWA) designed to simplify vegan meal planning. The app provides users with a complete 7-day rotating meal plan featuring 21 carefully crafted vegan recipes, nutritional information, health tips, and a subscription-based business model.

### 🎯 Project Goals

- Provide easy-to-follow vegan meal plans for beginners and experienced plant-based eaters
- Offer nutritionally balanced meals with complete macronutrient breakdowns
- Educate users about vegan nutrition, cooking techniques, and wellness
- Create an accessible, mobile-friendly PWA that works offline
- Establish a sustainable subscription-based revenue model

---

## ✨ Currently Completed Features

### ✅ Core Functionality

1. **User Authentication System**
   - Sign up / Login functionality
   - Secure password storage (client-side for MVP)
   - Session management with localStorage
   - User profile management

2. **7-Day Meal Planning**
   - Complete weekly meal rotation (21 unique meals)
   - Breakfast, lunch, and dinner for each day
   - Day-by-day navigation
   - Daily nutritional summaries
   - **NEW:** Gluten-free meal filtering
   - **NEW:** Quick meal indicators (under 15 minutes)

3. **Recipe Database**
   - 21 detailed vegan recipes with high-quality food photography
   - Complete ingredient lists
   - Step-by-step cooking instructions
   - Preparation time estimates
   - Nutritional information (calories, protein, carbs, fats)
   - **NEW:** Real meal images from Unsplash CDN
   - **NEW:** Gluten-free tags (11 GF meals, 52% of database)
   - **NEW:** Quick meal tags (4 quick meals, 19% of database)
   - Automatic emoji fallback if images fail to load

4. **Ad-Hoc Meal Plan Generator** ⚡ NEW
   - Custom meal plan creation based on preferences
   - Filter by gluten-free, quick meals, or meal type
   - Choose number of meals (3-21 meals)
   - 5 quick preset options
   - Randomized meal selection for variety

5. **Feedback & Support System** 💬 NEW
   - Comprehensive feedback submission form
   - Multiple feedback types (bug, suggestion, feature request, etc.)
   - 5-star rating system
   - Character counters for input fields
   - Feedback history tracking
   - FAQ section with common questions
   - Multiple contact methods

4. **Health & Wellness Tips**
   - 20 curated health tips
   - Categories: Nutrition, Cooking, Wellness
   - Filterable tip library
   - Random daily tip feature

5. **Subscription Management**
   - 7-day free trial system
   - Subscription status tracking
   - $9.99/month pricing model
   - Trial countdown and reminders

6. **User Dashboard**
   - Today's meal overview
   - Daily calorie and macro tracking
   - Quick access to all features
   - Personalized welcome

7. **Progressive Web App (PWA)**
   - Installable on Android devices
   - Offline functionality
   - Service worker caching
   - App-like experience
   - Responsive design for all screen sizes

8. **User Preferences**
   - Dietary preference settings
   - Email notification controls
   - Quick meal filters
   - Customizable experience

---

## 🚀 Functional Entry URIs

### Main Pages

| Page | Path/URI | Description |
|------|----------|-------------|
| **Home** | `/` or `/?page=dashboard` | Main dashboard with today's meals |
| **Meal Plans** | `/?page=meals` | Complete 7-day meal plan view |
| **Health Tips** | `/?page=tips` | Health and wellness tips library |
| **Account** | `/?page=account` | User profile and subscription management |

### Page States

- **Unauthenticated**: Login/Signup screen
- **Authenticated**: Full app access with navigation

### Local Storage Keys

The app uses localStorage for data persistence:

- `greenplate_user` - Current user session
- `greenplate_user_{email}` - User account data
- `greenplate_subscription` - Subscription status
- `greenplate_preferences` - User preferences

---

## 📊 Data Models & Structure

### User Model
```javascript
{
    name: String,
    email: String,
    password: String,
    createdAt: ISO Date String
}
```

### Subscription Model
```javascript
{
    status: 'trial' | 'active' | 'inactive',
    trialStartDate: ISO Date String,
    trialEndDate: ISO Date String,
    plan: 'premium',
    price: 9.99
}
```

### Meal Model
```javascript
{
    id: String,
    type: 'breakfast' | 'lunch' | 'dinner',
    name: String,
    icon: String (emoji),
    image: String (Unsplash CDN URL),
    prepTime: String,
    calories: Number,
    protein: Number,
    carbs: Number,
    fats: Number,
    glutenFree: Boolean,
    quickMeal: Boolean,
    description: String,
    ingredients: Array<String>,
    instructions: Array<String>
}
```

### Health Tip Model
```javascript
{
    id: String,
    category: 'nutrition' | 'cooking' | 'wellness',
    icon: String (emoji),
    title: String,
    content: String
}
```

---

## 🔧 Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with CSS Variables
- **Fonts**: Inter (body), Playfair Display (headings)
- **Icons**: Font Awesome 6.4.0
- **Images**: Unsplash CDN (free high-quality food photography)
- **Storage**: localStorage (client-side)
- **PWA**: Service Worker, Web App Manifest
- **Architecture**: Single Page Application (SPA)

---

## 📁 Project Structure

```
greenplate/
├── index.html                 # Main HTML file
├── manifest.json             # PWA manifest
├── service-worker.js         # Service worker for offline support
├── README.md                 # Project documentation
│
├── css/
│   └── style.css            # Main stylesheet
│
├── js/
│   ├── app.js               # Main application logic
│   ├── meals-data.js        # Meal database (21 recipes)
│   └── tips-data.js         # Health tips database
│
└── images/
    └── icon-placeholder.txt  # Icon generation instructions
```

---

## 🎨 Design System

### Color Palette

```css
Primary Green: #4CAF50
Primary Dark: #388E3C
Primary Light: #81C784
Secondary: #8BC34A
Accent: #FFC107
Danger: #F44336
```

### Typography

- **Body**: Inter (300, 400, 500, 600, 700)
- **Headings**: Playfair Display (600, 700)

### Design Principles

- Clean, modern aesthetics
- Mobile-first responsive design
- Natural, plant-based color scheme
- Accessible contrast ratios
- Intuitive navigation

---

## 🚧 Features Not Yet Implemented

### High Priority

1. **Stripe Payment Integration**
   - Real payment processing
   - Subscription billing
   - Payment method management
   - Invoice generation

2. **Backend API**
   - User authentication server
   - Database integration
   - Secure password hashing
   - Session management

3. **App Icons**
   - Generate PWA icons (72px - 512px)
   - Splash screens
   - App store assets

4. **Shopping List Generator**
   - Auto-generate ingredient lists
   - Combine ingredients from multiple meals
   - Serving size adjustments
   - Print/export functionality

### Medium Priority

5. **Recipe Search & Filter**
   - Search by ingredient
   - Filter by prep time
   - Dietary restrictions
   - Calorie ranges

6. **Favorite Meals**
   - Save favorite recipes
   - Custom meal plan creation
   - Recipe rating system

7. **Nutrition Tracking**
   - Daily calorie goals
   - Macro percentage tracking
   - Progress charts
   - Weekly reports

8. **Social Features**
   - Share recipes
   - Community meal plans
   - User reviews
   - Recipe photos

### Future Enhancements

9. **Video Content Integration**
   - Recipe demonstration videos
   - Cooking technique tutorials
   - Health tip videos

10. **Meal Customization**
    - Serving size adjustments
    - Ingredient substitutions
    - Allergy accommodations
    - Calorie customization

11. **Multi-language Support**
    - Spanish, French, German
    - Localized meal plans
    - Regional ingredient options

12. **Native Mobile Apps**
    - iOS App Store
    - Google Play Store
    - Push notifications
    - Camera integration for meal photos

---

## 🎯 Recommended Next Steps

### Phase 1: Essential Infrastructure (Week 1-2)
1. **Set up backend server** (Node.js/Express or Firebase)
2. **Implement real authentication** with JWT tokens
3. **Integrate Stripe** for subscription payments
4. **Generate and add app icons** for PWA
5. **Deploy to production** hosting (Vercel, Netlify, or custom server)

### Phase 2: Enhanced Features (Week 3-4)
6. **Build shopping list generator**
7. **Add recipe search and filtering**
8. **Implement favorite meals system**
9. **Create nutrition tracking dashboard**
10. **Add email notifications** for trial expiry

### Phase 3: Growth Features (Month 2)
11. **Develop social sharing capabilities**
12. **Add user-generated content** (reviews, photos)
13. **Create weekly meal plan variations**
14. **Implement meal customization options**
15. **Add analytics tracking** (Google Analytics)

### Phase 4: Scale & Monetize (Month 3+)
16. **Expand recipe library** (100+ recipes)
17. **Create seasonal meal plans**
18. **Develop premium tier features**
19. **Launch referral program**
20. **Build native mobile apps**

---

## 🔐 Security Considerations

### Current Implementation (MVP)
- Client-side authentication (development only)
- localStorage for session management
- No password encryption

### Production Requirements
- ✅ Implement server-side authentication
- ✅ Use bcrypt for password hashing
- ✅ JWT tokens for session management
- ✅ HTTPS/SSL certificate
- ✅ Rate limiting on API endpoints
- ✅ Input validation and sanitization
- ✅ CSRF protection
- ✅ Secure payment processing (PCI compliance)

---

## 📱 PWA Installation

### Android Installation
1. Open the app in Chrome or Edge browser
2. Tap the menu (⋮) and select "Add to Home Screen"
3. Confirm installation
4. App icon will appear on home screen
5. Launch as standalone app

### iOS Installation (Safari)
1. Open the app in Safari
2. Tap the Share button
3. Select "Add to Home Screen"
4. Confirm installation
5. Launch from home screen

---

## 🧪 Testing Checklist

### Functionality Testing
- [ ] User registration works
- [ ] Login/logout functions properly
- [ ] All 21 meals display correctly
- [ ] Day navigation works
- [ ] Recipe modal opens with full details
- [ ] Health tips filter by category
- [ ] Subscription trial activation
- [ ] Preferences save correctly
- [ ] Mobile navigation toggles properly

### Responsive Testing
- [ ] Desktop (1920x1080)
- [ ] Laptop (1366x768)
- [ ] Tablet (768x1024)
- [ ] Mobile (375x667)
- [ ] Large mobile (414x896)

### Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Chrome
- [ ] Mobile Safari

### PWA Testing
- [ ] Service worker registers
- [ ] Offline functionality works
- [ ] App is installable
- [ ] Icon displays correctly
- [ ] Splash screen shows

---

## 🚀 Deployment Instructions

### Prerequisites
- Web hosting service (Vercel, Netlify, or custom server)
- Domain name (optional but recommended)
- SSL certificate (provided by hosting service)

### Deployment Steps

1. **Choose hosting platform**
   - Recommended: Vercel or Netlify (free tier available)

2. **Prepare for deployment**
   ```bash
   # Ensure all files are committed
   git add .
   git commit -m "Ready for deployment"
   ```

3. **Deploy to Vercel** (recommended)
   ```bash
   npm install -g vercel
   vercel
   ```

4. **Deploy to Netlify**
   - Connect GitHub repository
   - Configure build settings
   - Deploy site

5. **Custom server deployment**
   - Upload files via FTP/SFTP
   - Configure web server (Apache/Nginx)
   - Set up SSL certificate

6. **Post-deployment**
   - Test all functionality
   - Verify PWA installation
   - Check mobile responsiveness
   - Test on multiple devices

---

## 📈 Analytics & Metrics to Track

1. **User Metrics**
   - Sign-ups per day/week/month
   - Active users (DAU/MAU)
   - User retention rate
   - Churn rate

2. **Engagement Metrics**
   - Average session duration
   - Pages per session
   - Recipe views
   - Favorite meals added

3. **Subscription Metrics**
   - Trial conversion rate
   - Subscription cancellation rate
   - Monthly recurring revenue (MRR)
   - Customer lifetime value (LTV)

4. **Technical Metrics**
   - Page load time
   - Error rate
   - PWA install rate
   - Offline usage

---

## 🤝 Contributing

This is currently an MVP/demo project. For production use:

1. Fork the repository
2. Create feature branch
3. Implement changes
4. Test thoroughly
5. Submit pull request

---

## 📄 License

This project is provided as-is for demonstration and educational purposes.

---

## 👥 Support & Contact

For questions, issues, or suggestions about GreenPlate:
- Create an issue in the repository
- Contact the development team
- Review documentation

---

## 🎉 Acknowledgments

- Recipe inspiration from vegan cooking communities
- Nutritional information from USDA database
- Icon fonts from Font Awesome
- Fonts from Google Fonts

---

## 📝 Version History

### v1.3.0 (Current) - Real Meal Images
- ✅ Professional food photography for all 21 meals
- ✅ Unsplash CDN integration
- ✅ Smart image fallback system
- ✅ Enhanced visual experience

### v1.2.0 - Feedback & Support
- ✅ Comprehensive feedback system
- ✅ User support features
- ✅ FAQ section and contact methods

### v1.1.0 - Gluten-Free & Quick Meals
- ✅ Gluten-free filtering (11 GF meals)
- ✅ Quick meal indicators (4 quick meals)
- ✅ Ad-hoc meal plan generator

### v1.0.0 - MVP Release
- ✅ Complete 7-day meal plan with 21 recipes
- ✅ User authentication system
- ✅ Subscription management (frontend)
- ✅ Health tips library
- ✅ PWA functionality
- ✅ Responsive design
- ✅ Offline support

### Future Versions
- v1.4.0: Shopping list generator
- v1.5.0: Recipe search and favorites
- v2.0.0: Backend integration + Stripe payments
- v3.0.0: Social features + Video content
- v4.0.0: Native mobile apps

---

**Built with 💚 for the vegan community**

*Start your plant-based journey with GreenPlate today!* 🌱
