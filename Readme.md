<div align="center">
  <img src="b28ff1b5afb6.jpg" alt="VOLT Athletics Gym Website Banner" width="100%" style="border-radius: 10px; margin-bottom: 20px;">

  <h1>⚡ VOLT ATHLETICS</h1>
  <p><strong>A Premium, High-Energy Dark-Mode Gym & Fitness Website</strong></p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
    <img src="https://img.shields.io/badge/Responsive-Yes-CCFF00?style=for-the-badge&logo=responsive-design&logoColor=black" alt="Responsive">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License">
  </p>

  <h4>
    <a href="#-key-features">Features</a> •
    <a href="#%EF%B8%8F-tech-stack">Tech Stack</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-interactive-modules">Interactive Modules</a> •
    <a href="#-deployment">Deployment</a>
  </h4>
</div>

---

## ⚡ Overview

**VOLT Athletics** is an ultra-modern, high-performance dark-mode gym website tailored for elite fitness clubs, cross-training facilities, and personal training studios. Built purely with semantic **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript**, it offers lightning-fast load times, flawless responsiveness, and rich user interactions with zero external heavy frameworks.

---

## 🚀 Key Features

- 🌓 **Cyberpunk Dark Aesthetic**: High-contrast dark UI with electric lime (`#CCFF00`) and charcoal accents.
- 📱 **Fully Responsive Design**: Fluid mobile navigation, hamburger menu, and adaptive layouts across all device sizes.
- 🗓️ **Interactive Class Schedule**: Dynamic JavaScript-powered category filter (All, Strength, Cardio, Mind & Body, Combat).
- 🧮 **Interactive BMI Calculator**: Live calculation with metric/imperial toggle and categorized health status indicator.
- 💳 **Flexible Membership Pricing**: Toggle between **Monthly** and **Annual** billing with discounted visual updates.
- 📋 **Free Trial Form Validation**: Fully client-side validated intake form with interactive success/error state feedback.
- 🏃 **Smooth UX & Animation**: Scroll-reveal transitions, micro-interactions, hovering states, and modern card designs.

---

## 🛠️ Tech Stack

- **Front-End Core**: `HTML5` (semantic structure, SEO-ready)
- **Styling & Utilities**: `Tailwind CSS` (via CDN with JIT compilation), Custom CSS Animations
- **Interactivity**: `Vanilla JavaScript` (ES6+, DOM manipulation, Event listeners)
- **Icons**: `Lucide Icons` / FontAwesome / SVG integration
- **Typography**: Google Fonts (`Inter`, `Oswald` for high-impact sports headlines)

---

## 💻 Quick Start

### 1. Clone the repository
```bash
git clone [https://github.com/your-username/volt-athletics-gym.git](https://github.com/your-username/volt-athletics-gym.git)
cd volt-athletics-gym

# Or via python
python -m http.server 8000

// Filter logic
filterBtns.forEach(btn => {
  btn.addEventListener('click', () => {
    const category = btn.dataset.filter;
    classCards.forEach(card => {
      if (category === 'all' || card.dataset.category === category) {
        card.style.display = 'block';
      } else {
        card.style.display = 'none';
      }
    });
  });
});