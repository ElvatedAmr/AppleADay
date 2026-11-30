# 🍏 ApplADay — Campus Food Allergy & Dietary Companion

**Live App:** [https://a-pple-a-day.netlify.app](https://a-pple-a-day.netlify.app)

ApplADay is a mobile-first Progressive Web App (PWA) designed to help college students manage food allergies and dietary restrictions on campus (modeled for the University of Maryland, College Park). Unlike traditional calorie trackers or static allergen menus, ApplADay combines **pre-meal campus safe-station lookups** with **zero-typing post-meal symptom tracking**.

---

## ✨ Key Features

* **Three-Tap Meal Check-In:** Log meals in under 10 seconds with zero typing—select mealtime, confirm **Safe Meal** or **Trigger / Reaction**, and track delayed symptoms.
* **Automatic GPS + Campus Location Override:** Uses the HTML5 Geolocation API to detect proximity to campus dining halls (*Yahentamitsi, 251 North, South Campus, Stamp Student Union*) with instant manual override.
* **Emergency EpiPen & 911 Protocol:** Selecting severe symptoms (*Trouble Breathing* or *Swelling*) immediately triggers a high-visibility emergency sheet with one-tap calling for **911** and **UMD Police**.
* **Dynamic Safe Spots & Insights:** Calculates personalized dining hall safety scores from local meal history and filters campus allergen-free stations (such as Yahentamitsi's *Purple Zone*) based on user restrictions.
* **Built-In Presentation Demo Mode:** Includes a one-tap *"Load 2-Week Sample Data"* feature in the Profile tab to populate realistic campus dining trends.

---

## 🎨 UX & Design Philosophy

* **Heuristic-Driven Design:** Built following usability evaluations of existing campus health portals and competitor apps (such as Fig and MyFitnessPal) to eliminate medical jargon, multi-step forms, and text entry friction.
* **Organic Vegetable Color Palette:** Designed with an editorial, high-contrast visual system—Warm Cauliflower Cream (`#FAF9F5`), Deep Kale Green (`#2D5A27`), Roasted Turmeric (`#D97706`), and Heirloom Tomato Red (`#C83E37`)—to communicate safety states clearly at a glance.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Vanilla JavaScript (ES6+), Tailwind CSS
* **APIs & Storage:** Browser Geolocation API, `localStorage` client-side persistence, PWA manifest support
* **Deployment:** Continuous deployment via GitHub + Netlify
