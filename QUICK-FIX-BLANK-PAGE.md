# ⚡ Quick Fix: Blank Page on Netlify

## 🚨 You see a blank page with no images and content

---

## ✅ **Try These (In Order)**

### **1. Wait 3 Seconds** ⏱️

The app has a loading screen. **Just wait 2-3 seconds!**

The login screen should appear automatically.

---

### **2. Hard Refresh** 🔄

Press: **`Ctrl + Shift + R`** (Windows) or **`Cmd + Shift + R`** (Mac)

This clears cache and reloads.

---

### **3. Check What You See** 👁️

**Do you see:**

- [ ] **"Loading GreenPlate..."** that never goes away?
- [ ] **Completely white/blank page**?
- [ ] **Error message**?

---

## 🔍 **If Loading Never Stops:**

### **Open Browser Console:**

1. Press **`F12`**
2. Click **"Console"** tab
3. Look for **red errors**

**Common errors:**

#### **"Failed to load resource: css/style.css"**
**Fix:** Files in wrong folder. Re-upload correctly (see below).

#### **"mealsDatabase is not defined"**
**Fix:** js/meals-data.js didn't upload. Re-upload JS files.

#### **No errors but stuck loading:**
**Fix:** Clear localStorage:
- F12 → Application → Clear storage → Clear site data
- Refresh page

---

## 📁 **Most Common Problem: Wrong Folder Structure**

### **❌ WRONG (Causes blank page):**
```
You dragged: "greenplate" folder

Netlify got:
└── greenplate/
    ├── index.html    ← Nested too deep!
    ├── css/
    └── js/
```

**Result:** Blank page (index.html not at root)

---

### **✅ CORRECT:**
```
You drag: Contents of greenplate folder

Netlify gets:
├── index.html        ← At root level ✓
├── css/
└── js/
```

**Result:** Works!

---

## 🔧 **How to Fix:**

### **Re-upload Correctly:**

1. **On your computer:**
   - Open the greenplate folder
   - **Select ALL files INSIDE** (index.html, css/, js/, etc.)
   - Do NOT select the folder itself

2. **Go to:** https://app.netlify.com/drop

3. **Drag the selected files** (not the folder)

4. **Drop** into Netlify

5. **Wait 30 seconds**

6. **Visit your URL again**

7. **Should work now!** ✨

---

## 🧪 **Test Your Upload**

Visit these URLs (replace YOUR-SITE with your Netlify URL):

### **Test 1: Main App**
```
https://YOUR-SITE.netlify.app
```
Should show login screen after 2 seconds.

### **Test 2: CSS File**
```
https://YOUR-SITE.netlify.app/css/style.css
```
Should show CSS code (not 404 error).

### **Test 3: JS File**
```
https://YOUR-SITE.netlify.app/js/app.js
```
Should show JavaScript code (not 404 error).

### **Test 4: Diagnostic**
```
https://YOUR-SITE.netlify.app/test-simple.html
```
Shows what's working/broken.

---

## ✅ **Quick Checklist**

- [ ] Waited 3 seconds after loading
- [ ] Tried hard refresh (Ctrl+Shift+R)
- [ ] Checked browser console for errors
- [ ] Verified CSS/JS files load (no 404)
- [ ] Re-uploaded with correct structure
- [ ] Tested diagnostic page

---

## 🎯 **What You Should See When Working:**

1. **Loading screen** (2 seconds)
2. **Login form** with green logo
3. **Email/password fields**
4. **"Sign up" link**

**After login:**
- Dashboard
- Meal plans
- **Real food images!** 📸

---

## 💬 **Still Stuck?**

Tell me:

1. **Your Netlify URL:**
2. **What you see:** (blank page, loading forever, error?)
3. **Console errors:** (F12 → Console → any red text?)
4. **CSS test:** Does https://YOUR-SITE.netlify.app/css/style.css work?

I'll help fix it! 🚀

---

## 🔑 **Most Likely Fix:**

**Re-upload files WITHOUT the parent folder.**

**Steps:**
1. Open greenplate folder on your computer
2. Select CONTENTS (not the folder)
3. Drag to Netlify Drop
4. index.html must be at root level
5. Done!

---

**The fix is usually just re-uploading with correct folder structure!** ✨
