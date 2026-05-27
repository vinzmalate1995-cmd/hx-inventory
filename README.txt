# HX Inventory App — Deployment Guide

## Files included:
- index.html — Main app
- manifest.json — PWA config
- sw.js — Offline service worker
- icon-192.png / icon-512.png — Add your own app icons (optional)

---

## Option A: Deploy to Netlify (FREE, Recommended)

1. Go to https://netlify.com and sign up for free
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the entire `inventory-app` folder
4. Done! You'll get a URL like: https://yourapp.netlify.app

To install on phone:
- Open the URL in Chrome (Android) or Safari (iPhone)
- Android: Tap the "Install" banner that appears, OR tap ⋮ menu → "Add to Home screen"
- iPhone: Tap Share button → "Add to Home Screen"

---

## Option B: Deploy to GitHub Pages (FREE)

1. Create a free account at https://github.com
2. Create a new repository (e.g. "hx-inventory")
3. Upload all files from this folder
4. Go to Settings → Pages → Source: main branch
5. Your app will be live at: https://yourusername.github.io/hx-inventory

---

## Option C: Local use only

Just open index.html in Chrome or Firefox on your phone/computer.
Note: Camera scanner may not work without HTTPS. Use manual barcode entry instead.

---

## App Icons (Optional)

For a proper app icon, create two PNG images:
- icon-192.png (192×192 pixels)
- icon-512.png (512×512 pixels)

Place them in the same folder as index.html.

---

## Features:
✅ Barcode scanner via phone camera
✅ Manual barcode entry
✅ Add / Edit / Delete products
✅ Search by name, barcode, or category
✅ Cost / Wholesale / Retail / Stock tracking
✅ Works offline (after first load)
✅ Installable as mobile app (PWA)
✅ Data saved locally on device
