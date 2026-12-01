# 🍏 ApplADay — Campus Food Allergy & Dietary Companion

[![Live Demo](https://img.shields.io/badge/Live_App-a--pple--a--day.netlify.app-2D5A27?style=for-the-badge)](https://a-pple-a-day.netlify.app)
[![Built for UMD](https://img.shields.io/badge/Campus-University_of_Maryland-C83E37?style=for-the-badge)](https://a-pple-a-day.netlify.app)

**ApplADay** is a mobile-first Progressive Web App (PWA) built to help college students navigate campus dining safely with food allergies and dietary restrictions. Designed around the University of Maryland, College Park dining ecosystem, it bridges the gap between **pre-meal allergen discovery** and **zero-friction post-meal symptom tracking**.

---

## 🚀 Why ApplADay?

Existing dietary apps either focus strictly on static ingredient lookups (like *Fig*) or require tedious manual food logging (like *MyFitnessPal*). **ApplADay** combines both ends of the dining journey into a single, 10-second mobile workflow:

* **Before You Eat:** Instant pre-meal allergen and safe-station lookups across campus dining halls (*Yahentamitsi Dining Hall, 251 North, South Campus Dining Hall, Stamp Student Union*).
* **After You Eat:** A zero-typing **Three-Tap Check-In** to log safe meals or flag delayed allergic reactions, building a personalized safety score for every dining spot on campus.

---

## ✨ Core Features

* **⚡ Three-Tap Meal Check-In:** Log any meal in under 10 seconds—select mealtime (*Breakfast, Lunch, Dinner, Late Night*), tap **Safe Meal** or **Trigger / Reaction**, and record symptoms with single-tap chips.
* **📍 Auto-GPS + Manual Campus Override:** Uses the HTML5 Geolocation API to detect nearby campus dining locations automatically, paired with a manual dropdown override for dense campus buildings.
* **🚨 Emergency EpiPen & 911 Protocol:** Selecting severe symptoms (*Trouble Breathing* or *Swelling*) immediately triggers a high-visibility emergency sheet with EpiPen reminders and one-tap dialing for **911** and **UMD Police (`301-405-3333`)**.
* **🥗 Personalized Safe Spots & Insights:** Dynamically calculates real dining hall safety percentages from local meal logs and filters campus allergen-free zones (such as Yahentamitsi's *Purple Zone*) against the user's saved dietary profile.
* **📊 Built-In Demo Mode:** Includes a one-tap *"Load 2-Week Sample Data"* toggle in the Profile tab to populate realistic 14-day campus dining trends for live usability testing and presentations.

---

## 🎨 UX Research & Design System

* **User-Centered Architecture:** Informed by heuristic evaluations of existing student health portals and pilot usability testing with college students managing dietary restrictions.
* **Organic Vegetable Color Palette:** Crafted with a clean, editorial aesthetic that avoids visual clutter and communicates safety states intuitively:
  * **Cauliflower Cream (`#FAF9F5`)** — Warm, low-glare background canvas
  * **Kale Green (`#2D5A27`)** — Verified safe meals and primary actions
  * **Roasted Turmeric (`#D97706`)** — Moderate caution and allergen advisories
  * **Heirloom Tomato (`#C83E37`)** — Trigger alerts and emergency protocols

---

## 🛠️ Tech Stack & Deployment

* **Frontend:** Semantic HTML5, Vanilla JavaScript (ES6+), Tailwind CSS
* **Browser APIs:** HTML5 Geolocation API, `localStorage` client-side persistence, PWA mobile web-app capabilities
* **CI/CD & Hosting:** Continuous deployment via **GitHub** and **Netlify** (`https://a-pple-a-day.netlify.app`)

---

## 📱 Run Locally or Install on Mobile

1. **Install as a Mobile App:** Open [`a-pple-a-day.netlify.app`](https://a-pple-a-day.netlify.app) on iOS Safari or Android Chrome and tap **Share → Add to Home Screen** (or **Install App**).
2. **Run Locally:** Clone this repository and open `index.html` directly in any modern browser—no build steps or dependencies required.
