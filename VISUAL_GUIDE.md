# 📱 Visual Installation Guide

A picture-by-picture guide to getting Domain Loop on your iPhone.

---

## Part 1: Deploy Your App ☁️

### Option A: GitHub Pages

**Step 1: Create Repository**
```
Go to: github.com
Click: [+] → "New repository"
Name: domain-loop-app
Make it: PUBLIC ✅
Click: [Create repository]
```

**Step 2: Upload Files**
```
Click: "uploading an existing file"
Drag: All 5 files into browser
Files needed:
  ✅ index.html
  ✅ manifest.json
  ✅ service-worker.js
  ✅ icon-192.png
  ✅ icon-512.png
Click: [Commit changes]
```

**Step 3: Enable Pages**
```
Click: Settings (top of page)
Click: Pages (left sidebar)
Under "Source": Select "main" branch
Click: [Save]
Wait: 1-2 minutes
```

**Step 4: Get Your URL**
```
Your URL will be:
https://YOUR-USERNAME.github.io/domain-loop-app/

Example:
https://johnsmith.github.io/domain-loop-app/

Copy this URL - you'll need it!
```

---

### Option B: Netlify (Faster!)

**Step 1: Sign Up**
```
Go to: netlify.com
Click: [Sign up]
Use: GitHub, GitLab, or email
```

**Step 2: Deploy**
```
Click: "Add new site"
Click: "Deploy manually"
Drag: Your entire pwa folder
Done! URL appears instantly
```

**Your URL looks like:**
```
https://cheerful-sunshine-123.netlify.app
```

---

## Part 2: Install on iPhone 📱

### Step 1: Open Safari
```
⚠️ IMPORTANT: Must use Safari (not Chrome!)

On your iPhone:
1. Open Safari app
2. Type your URL from Part 1
3. Wait for page to load
```

### Step 2: Find Share Button
```
Look at the BOTTOM of Safari:

[◁] [▷] [📱] [📖] [⋯]
           ↑
      This one!
      
It looks like a square with an arrow pointing up
```

### Step 3: Add to Home Screen
```
When you tap the Share button:

1. A menu slides up from bottom
2. Scroll DOWN through the options
3. Look for: "Add to Home Screen"
   (It has a + icon in a square)
4. Tap it
```

### Step 4: Confirm Installation
```
A dialog appears:

[Icon Preview]
Domain Loop
https://your-url...

Tap: [Add] (top right)
```

### Step 5: Find Your App
```
Look on your iPhone home screen

You should see a new icon:
🔄 Domain Loop

Tap it to open!
```

---

## Part 3: Test Everything ✅

### Test 1: App Opens Properly
```
What you should see:
✅ Full screen (no Safari bars at top/bottom)
✅ Purple gradient header
✅ "Good Morning/Afternoon/Evening, Sarah"
✅ Three colored circles (domains)
✅ Five icons at bottom (navigation)

What you should NOT see:
❌ Safari address bar
❌ Browser buttons
❌ Any browser UI
```

### Test 2: Navigation Works
```
Tap each bottom icon:

🏠 Home → Dashboard with stats
✅ Check-In → 3-step form
📊 Insights → Patterns and graphs  
💡 Actions → List of interventions
⋯ More → Settings menu

All should load instantly
```

### Test 3: Check-In Flow
```
1. Tap ✅ Check-In
2. See Step 1 of 3: Interoceptive
3. Move sliders
4. Select chips (tap them)
5. Tap [Continue]
6. See Step 2 of 3: Exteroceptive
7. Complete it
8. Tap [Continue]
9. See Step 3 of 3: Narrator
10. Complete it
11. Tap [Complete Check-In]
12. See ✅ success screen
```

### Test 4: Data Persists
```
1. Complete a check-in
2. Go to Home screen
3. Look at "Day Streak" number
4. Completely close the app
   (Swipe up to close)
5. Re-open the app
6. Streak number should still be there ✅
```

### Test 5: Offline Mode
```
1. Open the app (make sure it loads)
2. Turn on Airplane Mode ✈️
3. Close the app completely
4. Re-open the app
5. It should still work! ✅
6. Can't complete new check-ins
   (needs internet for full functionality)
```

---

## Common Visual Problems & Solutions

### Problem: Can't find "Add to Home Screen"

**What you might see:**
```
Share menu but no "Add to Home Screen" option
```

**Solution:**
```
1. Make sure you're in Safari (not Chrome)
2. Scroll DOWN in the share menu
3. It's usually in the second section
4. Look for icon: [+□]
```

---

### Problem: App opens in Safari (with address bar)

**What you see:**
```
Safari address bar at top
Browser buttons at bottom
```

**Solution:**
```
You didn't install it - you just bookmarked it
Go back and follow "Add to Home Screen" steps
The app icon should be on your home screen
```

---

### Problem: Icons show as question marks

**What you see:**
```
🔄 is replaced with ❓ or empty square
```

**Solution:**
```
Icons not uploaded correctly

Check that these exist in your repo:
- icon-192.png ✅
- icon-512.png ✅

They must be:
- Exactly those filenames
- In the same folder as index.html
- Actually .png files (not renamed .txt)
```

---

### Problem: White screen or won't load

**What you see:**
```
Blank white screen
Or loading forever
```

**Solution 1: Wrong URL**
```
Check your URL carefully
Should be something like:
https://username.github.io/repo-name/

NOT:
https://github.com/username/repo-name/
```

**Solution 2: Wait longer**
```
GitHub Pages takes 1-2 minutes
Netlify is instant
Be patient!
```

**Solution 3: Clear cache**
```
Settings → Safari → Clear History and Website Data
Try again
```

---

## Visual Troubleshooting

### Is it working?

**✅ GOOD - It's working:**
```
Home screen:
[App icon] 🔄 Domain Loop

App opens:
┌─────────────────────┐
│ 9:41        100% 🔋 │  ← No address bar
├─────────────────────┤
│                     │
│  Good Morning       │
│  Sarah              │
│                     │
│    🫀  🔄  🌍       │  ← Three circles
│                     │
│  ▂▂▂▂▂▂▂▂          │  ← Content
│                     │
├─────────────────────┤
│ 🏠 ✅ 📊 💡 ⋯     │  ← Bottom nav
└─────────────────────┘

Full screen, looks like an app!
```

**❌ BAD - Not working:**
```
Opens in Safari:
┌─────────────────────┐
│ ← → 🔄 AA aA       │  ← Safari controls
│ your-url.com        │  ← Address bar
├─────────────────────┤
│ Content here        │
├─────────────────────┤
│ [◁][▷][📱][📖][⋯] │  ← Safari buttons
└─────────────────────┘

This means you didn't install it
Go back to "Add to Home Screen"
```

---

## Quick Visual Checklist

### Before deploying:
- [ ] Generated icons (run create-icons.html)
- [ ] Have 5 files ready:
  - [ ] index.html
  - [ ] manifest.json
  - [ ] service-worker.js
  - [ ] icon-192.png
  - [ ] icon-512.png

### After uploading to GitHub/Netlify:
- [ ] Can access URL in Safari
- [ ] Page loads completely
- [ ] Can see app interface

### After installing on iPhone:
- [ ] Icon appears on home screen
- [ ] Icon looks correct (not ?)
- [ ] Opens in full screen
- [ ] No Safari UI visible
- [ ] All 5 tabs work
- [ ] Can complete check-in

### Final tests:
- [ ] Close and reopen - data stays
- [ ] Works in airplane mode
- [ ] Smooth, no lag
- [ ] Looks professional

---

## 🎉 Success!

If all the checkmarks are checked, congratulations!

You have a fully functional health app on your iPhone!

**What it took:**
- ⏱️ 10-15 minutes of your time
- 💰 $0 (completely free)
- 📱 Your iPhone
- 💻 A computer to upload files

**What you got:**
- 📱 Professional mobile app
- 💾 Local data storage
- 📊 Health tracking
- 🎯 Evidence-based interventions
- 🔄 Loop detection
- 📈 Progress tracking

Now use it for 1-2 weeks, gather feedback, and we'll build the full React Native version!

---

Need help? Check the other guides:
- `QUICK_START.md` - Step by step
- `INSTALLATION_GUIDE.md` - Detailed instructions
- `README.md` - Technical details
