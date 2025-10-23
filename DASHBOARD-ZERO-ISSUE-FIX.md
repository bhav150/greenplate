# 🔧 Dashboard Shows Zero Calories - Quick Fix

## 🚨 Problem

You see the dashboard but:
- Total Calories: **0**
- Protein: **0g**
- Carbs: **0g**
- Fats: **0g**

This means meals aren't loading properly.

---

## 🔍 **Quick Diagnosis**

Open browser console (F12) and check for errors:

### **Likely Errors:**

1. **"mealsDatabase is not defined"**
   - `js/meals-data.js` didn't load

2. **"Cannot read property 'meals' of undefined"**
   - Database loaded but structure is wrong

3. **No errors but still zeros**
   - Meals rendering but not calculating totals

---

## ✅ **Quick Fixes**

### **Fix 1: Hard Refresh**
Press **`Ctrl + Shift + R`** (or `Cmd + Shift + R`)

This clears cache and reloads everything fresh.

---

### **Fix 2: Check Browser Console**

1. Press **`F12`**
2. Go to **"Console"** tab
3. Look for red errors
4. **Take a screenshot** and tell me what it says

---

### **Fix 3: Test if Database Loaded**

In browser console (F12), paste this:

```javascript
console.log('Database:', typeof mealsDatabase);
console.log('Monday meals:', mealsDatabase?.monday?.meals);
```

**Expected result:**
```
Database: object
Monday meals: Array(3) [...]
```

**If you see "undefined":** meals-data.js didn't load

---

### **Fix 4: Check Network Tab**

1. Press **`F12`**
2. Go to **"Network"** tab
3. Refresh page
4. Look for **`meals-data.js`**
5. Check if it says **"200"** (success) or **"404"** (not found)

**If 404:** File didn't upload correctly

---

## 🔧 **Most Likely Solution: Re-upload JS Files**

The `js/meals-data.js` file probably didn't upload correctly.

### **Steps:**

1. **Go to Netlify dashboard**
2. **Click your site**
3. **Go to "Deploys"**
4. **Click "Trigger deploy"** → **"Clear cache and deploy"**
5. **Wait 30 seconds**
6. **Refresh your site**

---

## 📁 **Verify Files Uploaded**

In Netlify dashboard:

1. Click your site
2. Go to **"Deploys"**
3. Click latest deploy
4. Scroll to **"Deploy log"**
5. Look for:
   ```
   ✔ js/meals-data.js
   ✔ js/app.js
   ✔ js/tips-data.js
   ```

**If missing:** Re-upload the JS folder

---

## 🧪 **Test Direct File Access**

Visit these URLs (replace YOUR-SITE):

### **Test 1: meals-data.js**
```
https://YOUR-SITE.netlify.app/js/meals-data.js
```

**Expected:** JavaScript code shows  
**If 404:** File didn't upload

### **Test 2: app.js**
```
https://YOUR-SITE.netlify.app/js/app.js
```

**Expected:** JavaScript code shows  
**If 404:** File didn't upload

---

## 🎯 **Manual Fix: Re-upload JS Folder**

1. **Delete current site** (if needed)

2. **Re-upload with these files:**
   - index.html
   - manifest.json
   - service-worker.js
   - netlify.toml
   - **css/** folder
   - **js/** folder ← Make sure this uploads!
   - **images/** folder

3. **Verify js/ folder contains:**
   - app.js (41KB)
   - meals-data.js (42KB)
   - tips-data.js (8KB)

---

## 💡 **Check Folder Structure**

Make sure JS files are at correct path:

### **✅ CORRECT:**
```
Your Site/
├── index.html
└── js/
    ├── app.js
    ├── meals-data.js
    └── tips-data.js
```

### **❌ WRONG:**
```
Your Site/
└── greenplate/
    └── js/
        ├── app.js
        └── ...
```

---

## 🔍 **Debug in Console**

Paste this in browser console (F12) to diagnose:

```javascript
// Check if database exists
if (typeof mealsDatabase !== 'undefined') {
    console.log('✅ Database loaded');
    console.log('Days:', Object.keys(mealsDatabase));
    console.log('Monday meals:', mealsDatabase.monday.meals.length);
    
    // Check first meal
    const firstMeal = mealsDatabase.monday.meals[0];
    console.log('First meal:', firstMeal.name);
    console.log('Calories:', firstMeal.calories);
    console.log('Has image:', !!firstMeal.image);
} else {
    console.log('❌ Database NOT loaded - meals-data.js failed to load');
}
```

---

## 🎯 **What Should Happen**

When working correctly:

1. **Dashboard loads**
2. **Shows "Monday"** (or current day)
3. **Shows 3 meal cards** with real food images
4. **Total calories**: ~1470 (for Monday)
5. **Protein**: ~48g
6. **Carbs**: ~208g
7. **Fats**: ~34g

---

## 📝 **Checklist**

Try these in order:

- [ ] Hard refresh (Ctrl+Shift+R)
- [ ] Check browser console for errors
- [ ] Test if database loaded (paste console test)
- [ ] Check Network tab for 404 errors
- [ ] Verify js/meals-data.js URL works
- [ ] Trigger "Clear cache and deploy" in Netlify
- [ ] Re-upload js/ folder if needed

---

## 💬 **Tell Me**

After trying these fixes, tell me:

1. **Console errors:** Any red errors in F12 → Console?
2. **Database test:** What did the console.log show?
3. **Network:** Does js/meals-data.js show 200 or 404?
4. **Direct URL:** Does the meals-data.js URL work?

I'll help you fix it! 🚀

---

## 🎯 **Quick Test**

**Easiest way to test:**

1. Open: `https://YOUR-SITE.netlify.app/test-simple.html`
2. This diagnostic page will show exactly what's broken
3. Take screenshot and share with me

---

**Most likely: js/meals-data.js didn't upload. Try "Clear cache and deploy" in Netlify!** ✨
