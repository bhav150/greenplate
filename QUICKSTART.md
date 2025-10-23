# 🚀 GreenPlate Quick Start Guide

Get your vegan meal planning app up and running in minutes!

## 📋 What's Included

Your GreenPlate MVP includes:
- ✅ 21 complete vegan recipes (7-day meal plan)
- ✅ User authentication system
- ✅ Subscription management ($9.99/month with 7-day free trial)
- ✅ 20 health & wellness tips
- ✅ Progressive Web App (PWA) for Android
- ✅ Fully responsive design
- ✅ Offline functionality

## 🎯 Launch in 3 Steps

### Step 1: Test Locally

1. Open `index.html` in a modern web browser (Chrome, Firefox, Edge, Safari)
2. The app will automatically load
3. Create an account and explore all features

**Test these features:**
- Sign up with any email/password
- Browse the 7-day meal plan
- Click on meals to see full recipes
- Navigate through different days
- Activate the free trial
- View health tips
- Update account preferences

### Step 2: Deploy to Production

**Option A: Vercel (Recommended - Free)**

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy (from project directory)
vercel
```

**Option B: Netlify (Also Free)**

1. Drag and drop the entire project folder to [Netlify Drop](https://app.netlify.com/drop)
2. Your site is live instantly!

**Option C: GitHub Pages**

1. Create a new GitHub repository
2. Upload all project files
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `username.github.io/repository-name`

### Step 3: Add App Icons (Optional but Recommended)

Generate PWA icons using [PWA Asset Generator](https://www.pwabuilder.com/imageGenerator):

1. Create a 512x512px icon with:
   - Green leaf symbol (🌱)
   - Gradient background (#4CAF50 → #8BC34A)
   - "GreenPlate" text (optional)

2. Upload to generator to create all sizes

3. Place generated icons in `/images/` folder:
   - icon-72.png
   - icon-96.png
   - icon-128.png
   - icon-144.png
   - icon-152.png
   - icon-192.png
   - icon-384.png
   - icon-512.png

4. Icons are already configured in `manifest.json`

## 🎨 Customization Quick Tips

### Change App Name
1. Edit `index.html` - Update `<title>` tag
2. Edit `manifest.json` - Update `name` and `short_name`
3. Edit `index.html` - Update logo text in auth screen

### Change Colors
Open `css/style.css` and modify CSS variables at the top:
```css
:root {
    --primary-color: #4CAF50;    /* Main green */
    --primary-dark: #388E3C;     /* Dark green */
    --secondary-color: #8BC34A;  /* Light green */
    /* ... other colors ... */
}
```

### Change Subscription Price
1. Edit `index.html` - Update price displays
2. Edit `js/app.js` - Update `price: 9.99` in subscription object

### Add More Meals
1. Open `js/meals-data.js`
2. Follow the existing meal structure
3. Add new meal objects to the appropriate day

## 🔧 Integrating Payment Processing

To accept real payments, integrate Stripe:

### 1. Create Stripe Account
Sign up at [stripe.com](https://stripe.com)

### 2. Add Stripe.js
Add to `index.html` before closing `</head>`:
```html
<script src="https://js.stripe.com/v3/"></script>
```

### 3. Update Subscription Handler
In `js/app.js`, modify `confirmSubscription()` function:
```javascript
async function confirmSubscription() {
    const stripe = Stripe('YOUR_PUBLISHABLE_KEY');
    
    // Create checkout session
    const response = await fetch('/create-checkout-session', {
        method: 'POST',
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify({
            priceId: 'price_xxx', // Your Stripe price ID
            customerId: appState.currentUser.id
        })
    });
    
    const session = await response.json();
    
    // Redirect to Stripe Checkout
    const result = await stripe.redirectToCheckout({
        sessionId: session.id
    });
}
```

### 4. Set Up Backend
You'll need a server to handle Stripe webhooks:
- Create checkout sessions
- Handle subscription events
- Manage subscription status

**Recommended:** Use [Stripe's official guides](https://stripe.com/docs/billing/quickstart)

## 📱 Testing PWA Installation

### On Android
1. Open your deployed site in Chrome
2. Look for "Add to Home Screen" prompt
3. Or tap menu (⋮) → "Install app"
4. Confirm installation
5. Find GreenPlate icon on home screen

### On Desktop Chrome
1. Look for install icon in address bar
2. Click to install as desktop app
3. App opens in standalone window

## 🔐 Production Security Checklist

Before launching to real users:

- [ ] Set up proper backend server (Node.js, Python, PHP, etc.)
- [ ] Implement server-side authentication with JWT
- [ ] Hash passwords with bcrypt (never store plain text)
- [ ] Enable HTTPS/SSL on your domain
- [ ] Add rate limiting to prevent abuse
- [ ] Validate all user inputs server-side
- [ ] Set up database (PostgreSQL, MongoDB, MySQL)
- [ ] Configure CORS properly
- [ ] Add error logging and monitoring
- [ ] Set up automated backups

## 🎯 MVP vs Production Feature Comparison

| Feature | MVP (Current) | Production Needed |
|---------|--------------|-------------------|
| User Auth | ✅ Client-side | Server-side + JWT |
| Payments | ❌ Placeholder | Stripe integration |
| Database | localStorage | PostgreSQL/MongoDB |
| Password Security | ❌ Plain text | bcrypt hashing |
| API | ❌ None | REST API |
| Email | ❌ None | SendGrid/Mailgun |
| Analytics | ❌ None | Google Analytics |
| Error Tracking | ❌ None | Sentry/LogRocket |

## 📞 Need Help?

### Common Issues

**Q: App won't install on Android**
- Ensure HTTPS is enabled (required for PWA)
- Check that `manifest.json` is accessible
- Verify service worker registers successfully

**Q: Images/icons not showing**
- Generate and add icon files to `/images/`
- Check file names match `manifest.json`
- Clear cache and reload

**Q: Offline mode not working**
- Check browser console for service worker errors
- Ensure all files are cached in `service-worker.js`
- Test after full page reload

**Q: Login not persisting**
- Check if localStorage is enabled in browser
- Ensure you're not in incognito/private mode
- Clear browser cache and try again

### Resources
- Full documentation: `README.md`
- Code structure: All files include detailed comments
- PWA testing: [web.dev/pwa](https://web.dev/pwa/)
- Stripe docs: [stripe.com/docs](https://stripe.com/docs)

## 🎉 You're Ready to Launch!

Your GreenPlate vegan meal planner MVP is ready to use. Start by:

1. ✅ Testing locally
2. ✅ Deploying to your preferred hosting
3. ✅ Sharing with beta users
4. ✅ Gathering feedback
5. ✅ Planning next features

**Remember:** This is an MVP. Plan to implement proper backend, security, and payment processing before accepting real user payments.

---

**Happy meal planning! 🌱**

*For detailed technical documentation, see `README.md`*
