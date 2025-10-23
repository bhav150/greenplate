# 🌐 How to Publish GreenPlate to Your Own Domain

## Complete Guide to Using Your Custom Domain

---

## 📋 **Prerequisites**

Before you start:
- ✅ You own a domain (e.g., `greenplate.com`, `myvegandiet.com`)
- ✅ Access to your domain registrar (GoDaddy, Namecheap, Google Domains, etc.)
- ✅ GreenPlate files ready to deploy

---

## 🎯 **Two Main Options**

### **Option 1: Traditional Web Hosting** (Full Control)
- Upload files via FTP/cPanel
- Your domain points directly to your hosting
- Examples: Bluehost, SiteGround, HostGator

### **Option 2: Netlify/Vercel + Custom Domain** (Easiest)
- Deploy to Netlify/Vercel first
- Then connect your custom domain
- Free SSL, CDN, automatic deployments

**I recommend Option 2 (Netlify) - it's easier and better!**

---

## 🚀 **OPTION 1: Traditional Web Hosting**

### Step 1: Choose a Web Host

Popular hosting providers:
- **Bluehost** - $2.95/month, includes domain
- **SiteGround** - $3.99/month, great support
- **HostGator** - $2.75/month, beginner friendly
- **Hostinger** - $1.99/month, very affordable
- **DreamHost** - $2.59/month, reliable

### Step 2: Connect Your Domain

If you bought domain separately:
1. Log into your hosting account
2. Go to **"Domains"** or **"Add Domain"**
3. Enter your domain name
4. Update nameservers at your domain registrar
5. Wait 24-48 hours for DNS propagation

### Step 3: Upload Files via FTP

**Using FileZilla (Free FTP Client):**

1. **Download FileZilla:** https://filezilla-project.org

2. **Get FTP credentials from your host:**
   - FTP Host: `ftp.yourdomain.com`
   - Username: (from hosting email)
   - Password: (from hosting email)
   - Port: 21

3. **Connect to your server:**
   - Open FileZilla
   - Enter FTP credentials
   - Click "Quickconnect"

4. **Upload GreenPlate files:**
   - Navigate to `public_html` or `www` folder (right side)
   - Select these files on left side:
     - `index.html`
     - `manifest.json`
     - `service-worker.js`
     - `css/` folder
     - `js/` folder
     - `images/` folder
   - Drag to right side to upload
   - Wait for upload to complete

5. **Visit your domain:**
   - Go to `https://yourdomain.com`
   - Your GreenPlate app should be live!

### Step 4: Enable SSL (HTTPS)

**In cPanel:**
1. Find **"SSL/TLS"** or **"Let's Encrypt"**
2. Click **"Install Free SSL"**
3. Select your domain
4. Wait 5-10 minutes
5. Your site now has HTTPS! 🔒

---

## 🌟 **OPTION 2: Netlify + Custom Domain** (Recommended)

This is the **easiest and best** method!

### Why Netlify?
- ✅ Free SSL certificate (HTTPS)
- ✅ Global CDN (fast worldwide)
- ✅ Automatic deployments
- ✅ No server management
- ✅ Better performance
- ✅ Free hosting (for personal projects)

---

### Step-by-Step: Netlify + Custom Domain

#### **Phase 1: Deploy to Netlify**

1. **Go to Netlify:**
   - Visit: https://app.netlify.com/drop
   - Or sign up: https://app.netlify.com/signup

2. **Deploy GreenPlate:**
   - Drag your project folder to Netlify
   - Wait 30 seconds
   - You'll get a URL like: `https://random-name-12345.netlify.app`

3. **Test the deployment:**
   - Visit the Netlify URL
   - Make sure everything works
   - Check that images load

#### **Phase 2: Add Your Custom Domain**

1. **Go to Site Settings:**
   - In Netlify dashboard
   - Select your GreenPlate site
   - Click **"Domain settings"**

2. **Add Custom Domain:**
   - Click **"Add custom domain"**
   - Enter your domain: `yourdomain.com`
   - Click **"Verify"**
   - Click **"Add domain"**

3. **Choose DNS Method:**

   **Method A: Use Netlify DNS** (Easier)
   - Click **"Use Netlify DNS"**
   - Netlify will show you nameservers
   - Go to next step

   **Method B: Keep Your DNS** (Manual)
   - You'll add DNS records manually
   - See "DNS Records Setup" section below

---

### **Phase 3: Update Domain Nameservers**

#### **If Using Netlify DNS:**

Netlify will give you nameservers like:
```
dns1.p01.nsone.net
dns2.p01.nsone.net
dns3.p01.nsone.net
dns4.p01.nsone.net
```

**Update at your domain registrar:**

##### **GoDaddy:**
1. Log into GoDaddy.com
2. Go to **"My Products"** → **"Domains"**
3. Click your domain → **"Manage DNS"**
4. Scroll to **"Nameservers"**
5. Click **"Change"** → **"Custom"**
6. Enter Netlify's nameservers
7. Click **"Save"**

##### **Namecheap:**
1. Log into Namecheap.com
2. Go to **"Domain List"**
3. Click **"Manage"** next to your domain
4. Find **"Nameservers"** section
5. Select **"Custom DNS"**
6. Enter Netlify's nameservers
7. Click green checkmark to save

##### **Google Domains:**
1. Log into domains.google.com
2. Click your domain
3. Go to **"DNS"** tab
4. Click **"Custom name servers"**
5. Enter Netlify's nameservers
6. Click **"Save"**

##### **Cloudflare:**
1. Log into Cloudflare.com
2. Select your domain
3. Go to **"DNS"** settings
4. Add Netlify's nameservers
5. Save changes

**Wait 24-48 hours for DNS to propagate worldwide**

---

### **Phase 4: Configure SSL**

**Netlify automatically provides FREE SSL:**

1. After DNS propagates, go back to Netlify
2. Domain settings → **"HTTPS"**
3. Click **"Verify DNS configuration"**
4. Click **"Provision certificate"**
5. Wait 5 minutes
6. SSL certificate installed! 🔒

**Your site is now:**
- ✅ Live at `https://yourdomain.com`
- ✅ Secure with HTTPS
- ✅ On global CDN (fast)
- ✅ Automatically deployed

---

## 🔧 **DNS Records Setup** (If Not Using Netlify DNS)

If you want to keep your current DNS provider:

### **Add These DNS Records:**

#### **For Root Domain** (yourdomain.com):

**Add A Record:**
```
Type: A
Name: @ (or blank)
Value: 75.2.60.5 (Netlify's IP)
TTL: 3600
```

#### **For WWW Subdomain** (www.yourdomain.com):

**Add CNAME Record:**
```
Type: CNAME
Name: www
Value: your-site-name.netlify.app
TTL: 3600
```

### **Where to Add These:**

#### **In GoDaddy:**
1. **"My Products"** → **"Domains"** → **"Manage DNS"**
2. Scroll to **"Records"** section
3. Click **"Add"** for each record
4. Enter details above
5. Click **"Save"**

#### **In Namecheap:**
1. **"Domain List"** → **"Manage"** → **"Advanced DNS"**
2. Click **"Add New Record"**
3. Enter details above
4. Click green checkmark

#### **In Cloudflare:**
1. **DNS** tab
2. Click **"Add record"**
3. Enter details above
4. Click **"Save"**

---

## ⏱️ **DNS Propagation Time**

After updating DNS:
- **Minimum:** 1-2 hours
- **Average:** 4-8 hours
- **Maximum:** 24-48 hours
- **Global:** Up to 72 hours

### **Check DNS Propagation:**
- Visit: https://whatsmydns.net
- Enter your domain
- Check if changes are worldwide

---

## 🎯 **Domain Configuration Examples**

### **Example 1: Root Domain Only**
- Domain: `greenplate.com`
- Redirects: `www.greenplate.com` → `greenplate.com`
- Users see: `https://greenplate.com`

### **Example 2: WWW Domain**
- Domain: `www.greenplate.com`
- Redirects: `greenplate.com` → `www.greenplate.com`
- Users see: `https://www.greenplate.com`

### **Example 3: Subdomain**
- Domain: `app.greenplate.com`
- Main site: `greenplate.com` (different content)
- App at: `https://app.greenplate.com`

**Netlify handles all redirects automatically!**

---

## 🔒 **SSL Certificate Setup**

### **With Netlify:**
- ✅ **Automatic** - Netlify provides free SSL
- ✅ **Let's Encrypt** certificate
- ✅ **Auto-renewal** (never expires)
- ✅ **No configuration needed**

### **With Traditional Hosting:**

#### **cPanel (Let's Encrypt):**
1. Log into cPanel
2. Find **"SSL/TLS Status"** or **"Let's Encrypt SSL"**
3. Check your domain
4. Click **"Install"** or **"Enable"**
5. Wait 5 minutes
6. SSL active!

#### **Force HTTPS:**

Create `.htaccess` file in `public_html`:
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

This redirects all HTTP to HTTPS.

---

## 📧 **Email Setup** (Optional)

### **Want Email at Your Domain?**

Example: `hello@greenplate.com`

#### **Option 1: Google Workspace** ($6/month)
- Professional Gmail with your domain
- Visit: https://workspace.google.com

#### **Option 2: Zoho Mail** (Free for 5 users)
- Free email hosting
- Visit: https://www.zoho.com/mail

#### **Option 3: Your Web Host**
- Most hosts include free email
- Create in cPanel → **"Email Accounts"**

#### **Add MX Records:**

In your DNS settings:
```
Type: MX
Priority: 10
Value: (provided by email service)
```

---

## ✅ **Post-Deployment Checklist**

After your domain is live:

- [ ] Visit `https://yourdomain.com`
- [ ] Check SSL certificate (lock icon in browser)
- [ ] Test signup/login
- [ ] Verify images load (real food photos)
- [ ] Test on mobile
- [ ] Try `www.yourdomain.com` (should redirect)
- [ ] Test meal generator
- [ ] Test feedback form
- [ ] Install as PWA
- [ ] Check page speed: https://pagespeed.web.dev

---

## 🐛 **Troubleshooting**

### **Domain Not Working After 48 Hours:**
- Check nameservers at registrar
- Verify DNS records are correct
- Clear browser cache (Ctrl+Shift+R)
- Try different browser or device

### **SSL Certificate Not Installing:**
- Wait longer (can take 24 hours)
- Verify DNS is fully propagated
- Check that domain points to correct server
- Contact Netlify support

### **Images Not Showing:**
- Hard refresh (Ctrl+Shift+R)
- Clear service worker cache
- See IMAGE-TROUBLESHOOTING.md

### **"Site Not Secure" Warning:**
- SSL certificate still provisioning
- Wait 1-2 hours
- Force HTTPS in Netlify settings

---

## 💰 **Cost Breakdown**

### **Option 1: Traditional Hosting**
- Domain: $10-15/year
- Hosting: $2-10/month
- SSL: Free (Let's Encrypt)
- **Total: ~$50-130/year**

### **Option 2: Netlify + Domain**
- Domain: $10-15/year
- Netlify: FREE
- SSL: FREE
- CDN: FREE
- **Total: ~$10-15/year**

**Netlify is cheaper and better! 🎉**

---

## 🎯 **Recommended Setup**

**Best Setup for GreenPlate:**

1. **Buy domain** from Namecheap or Google Domains ($12/year)
2. **Deploy to Netlify** (free)
3. **Connect custom domain** to Netlify
4. **Use Netlify DNS** (easier)
5. **Enable SSL** (automatic)

**Result:**
- ✅ Your domain: `https://greenplate.com`
- ✅ HTTPS security
- ✅ Global CDN
- ✅ Fast loading
- ✅ Auto-deployments
- ✅ Cost: ~$12/year

---

## 📚 **Helpful Resources**

### **Domain Registrars:**
- **Namecheap:** https://www.namecheap.com
- **Google Domains:** https://domains.google.com
- **Cloudflare:** https://www.cloudflare.com/products/registrar

### **Hosting Platforms:**
- **Netlify:** https://www.netlify.com
- **Vercel:** https://vercel.com
- **GitHub Pages:** https://pages.github.com

### **DNS Tools:**
- **Check DNS:** https://whatsmydns.net
- **DNS Checker:** https://dnschecker.org
- **SSL Checker:** https://www.sslshopper.com/ssl-checker.html

---

## 🎉 **You're Ready!**

### **Quick Summary:**

1. **Deploy to Netlify** (use Publish tab or drag files)
2. **Get a domain** (Namecheap, Google Domains, etc.)
3. **Add domain to Netlify** (Site settings → Add domain)
4. **Update nameservers** (at your domain registrar)
5. **Wait for DNS** (24-48 hours)
6. **SSL auto-installs** (free HTTPS)
7. **Your site is live!** 🎉

**Your GreenPlate app will be live at `https://yourdomain.com` with:**
- ✅ Custom domain
- ✅ HTTPS security
- ✅ Real meal images
- ✅ Fast global CDN
- ✅ Professional appearance

---

**Questions?** Check the troubleshooting section or domain registrar's support docs!
