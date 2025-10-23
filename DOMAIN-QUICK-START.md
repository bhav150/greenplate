# 🌐 Quick Guide: Publish to Your Own Domain

## Simple 5-Step Process

---

## 🎯 **Step 1: Deploy to Netlify First**

### **Use the Publish Tab:**
- Click **"Publish"** in this interface
- Follow the wizard
- Get a Netlify URL

### **OR use Netlify Drop:**
- Go to https://app.netlify.com/drop
- Drag your GreenPlate folder
- Get URL like: `https://greenplate-abc123.netlify.app`

**Test it works before connecting domain!**

---

## 🎯 **Step 2: Get a Domain**

### **Buy a Domain:**

Choose a registrar:
- **Namecheap** - https://www.namecheap.com (~$12/year)
- **Google Domains** - https://domains.google.com (~$12/year)
- **GoDaddy** - https://www.godaddy.com (~$15/year)

Search for: `yourname-vegan.com`, `greenplate-meals.com`, etc.

**Purchase the domain you want.**

---

## 🎯 **Step 3: Connect Domain to Netlify**

### **In Netlify Dashboard:**

1. Click your GreenPlate site
2. Go to **"Domain settings"**
3. Click **"Add custom domain"**
4. Enter: `yourdomain.com`
5. Click **"Verify"** → **"Add domain"**
6. Choose **"Use Netlify DNS"** (easier!)

**Netlify will show you 4 nameservers - copy them!**

Example:
```
dns1.p01.nsone.net
dns2.p01.nsone.net
dns3.p01.nsone.net
dns4.p01.nsone.net
```

---

## 🎯 **Step 4: Update Nameservers**

### **At Your Domain Registrar:**

#### **Namecheap:**
1. Login → Domain List → Manage
2. Find **"Nameservers"** section
3. Select **"Custom DNS"**
4. Paste Netlify's 4 nameservers
5. Save ✓

#### **Google Domains:**
1. Login → Select domain → DNS
2. Click **"Custom name servers"**
3. Paste Netlify's 4 nameservers
4. Save ✓

#### **GoDaddy:**
1. Login → My Products → Domains → Manage DNS
2. Scroll to **"Nameservers"**
3. Click **"Change"** → **"Custom"**
4. Paste Netlify's 4 nameservers
5. Save ✓

---

## 🎯 **Step 5: Wait & Enable SSL**

### **Wait for DNS Propagation:**
- **Time:** 1-48 hours (usually 4-8 hours)
- **Check:** https://whatsmydns.net

### **After DNS Propagates:**

1. Go back to Netlify → Domain settings
2. Scroll to **"HTTPS"**
3. Click **"Verify DNS configuration"**
4. Click **"Provision certificate"**
5. Wait 5 minutes
6. **Done!** 🔒

**Your site is now live at `https://yourdomain.com`**

---

## ✅ **What You Get**

After completing these 5 steps:

- ✅ Custom domain: `https://yourdomain.com`
- ✅ HTTPS/SSL security (free)
- ✅ Global CDN (fast worldwide)
- ✅ Real meal images
- ✅ Professional website
- ✅ Auto-deployments
- ✅ **Cost: ~$12/year (just domain)**

---

## 🚀 **Example Timeline**

### **Day 1:**
- 10:00 AM - Deploy to Netlify (5 minutes)
- 10:10 AM - Buy domain (10 minutes)
- 10:20 AM - Add domain to Netlify (5 minutes)
- 10:25 AM - Update nameservers (5 minutes)
- **Total: 25 minutes of work**

### **Day 1-2:**
- DNS propagation (automatic, just wait)

### **Day 2:**
- Enable SSL (5 minutes)
- **Your site is live!** 🎉

---

## 💡 **Quick Tips**

### **Domain Name Ideas:**
- `greenplate-app.com`
- `veganmealplanner.com`
- `yourname-vegan.com`
- `plantbasedmeals.app`
- `vegandietplan.net`

### **Cost:**
- Domain: $10-15/year
- Netlify hosting: **FREE**
- SSL certificate: **FREE**
- CDN: **FREE**
- **Total: ~$12/year**

### **Best Registrars:**
1. **Namecheap** - Cheapest, easy to use
2. **Google Domains** - Clean interface
3. **Cloudflare** - Advanced features

---

## 🔥 **Super Quick Version**

1. Deploy to Netlify → Get URL
2. Buy domain → Get yourdomain.com
3. Add domain in Netlify → Get nameservers
4. Update nameservers at registrar → Save
5. Wait 24 hours → Enable SSL
6. **Live!** ✨

---

## 🎯 **Visual Flow**

```
GreenPlate Files
      ↓
[Deploy to Netlify]
      ↓
https://random-name.netlify.app
      ↓
[Buy Domain] → yourdomain.com
      ↓
[Connect in Netlify]
      ↓
[Update Nameservers]
      ↓
[Wait 24h for DNS]
      ↓
[Enable SSL]
      ↓
https://yourdomain.com ✨
```

---

## 📝 **Checklist**

- [ ] Deployed to Netlify (site works)
- [ ] Bought domain from registrar
- [ ] Added domain in Netlify
- [ ] Copied nameservers from Netlify
- [ ] Updated nameservers at registrar
- [ ] Waited for DNS (check whatsmydns.net)
- [ ] Enabled SSL in Netlify
- [ ] Tested: `https://yourdomain.com` loads
- [ ] Verified SSL (lock icon in browser)
- [ ] Tested on mobile

---

## 🆘 **Need Help?**

See the full guide: **`CUSTOM-DOMAIN-GUIDE.md`**

It includes:
- Detailed instructions for each registrar
- Troubleshooting tips
- DNS record setup
- SSL configuration
- Email setup
- And more!

---

## 🎉 **You're Ready!**

**Just follow these 5 steps and your GreenPlate app will be live on your own domain in 24-48 hours!**

**Start with Step 1: Deploy to Netlify** 🚀
