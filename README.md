# ✨ Modern Countdown Timers

A curated collection of 5 premium, modern, and fully responsive countdown timer designs built with HTML, Vanilla CSS, and lightweight JavaScript. Designed to match modern web standards, these layouts are ready to drop into any "Coming Soon" page, landing page, event page, or product launch website.

---

## 🎨 Design Showcase

This repository includes 5 unique layout styles to fit any brand aesthetic:

### 1. Minimalist & Clean (`Design 1`)
- **Aesthetic**: Light gradient backdrop, sleek typography, clean colon separators.
- **Vibe**: Tech, corporate landing pages, or portfolio updates.
- **Font**: Space Grotesk & Inter.

### 2. Glassmorphic Food/Lifestyle (`Design 2`)
- **Aesthetic**: Overlay on a stunning Unsplash background with frosted-glass container boxes (`backdrop-filter: blur()`).
- **Vibe**: Restaurants, culinary launches, event teasers, lifestyle events.
- **Font**: Space Grotesk & Inter.

### 3. Interactive Floating Cards (`Design 3`)
- **Aesthetic**: Multi-column layout with individual cards that lift on hover (`translateY`). Features a dark gradient contrast card for the seconds unit.
- **Vibe**: Modern SaaS, startup landing pages, product releases.
- **Font**: Space Grotesk & Inter.

### 4. Vibrant Gradient Blocks (`Design 4`)
- **Aesthetic**: Colorful linear-gradient blocks (coral-pink, pastel-purple, fresh-green, and electric-blue) with hover lift animations and soft text-shadows.
- **Vibe**: Creative agencies, festivals, community events, app launches.
- **Font**: Space Grotesk & Inter.

### 5. Eclipse / Celestial Dark Mode (`Design 5`)
- **Aesthetic**: Deep dark overlay on a cosmic background, glowing thin font weight, and custom large spacing separators.
- **Vibe**: Astronomy, cosmic events, hardware releases, luxury products, high-end design portals.
- **Font**: Space Grotesk & Inter.

---

## 🚀 Features

*   **100% Responsive**: Tailored breakpoints using CSS Media Queries that adapt fluidly down to ultra-small screens (320px).
*   **Vanilla Stack**: Zero dependencies or heavy frameworks. Pure HTML5, CSS3, and vanilla ES6 JavaScript.
*   **Premium Fonts**: Integrated Google Fonts (Inter, Space Grotesk, Poppins).
*   **Glassmorphic Design**: Utilizes CSS backdrop-filters, subtle gradients, and custom animations.
*   **Dynamic Countdown Logic**: Calculates remaining days, hours, minutes, and seconds, updating automatically. Automatically triggers a `"LAUNCHED!"` status if the target date has passed.

---

## 📂 Repository Structure

```bash
├── index.html     # HTML structure and localized script for countdown logic
├── style.css      # Core styles, modern gradients, CSS Grid layouts, and responsive media queries
└── README.md      # Project documentation
```

---

## 🔧 Installation & Usage

Since this is a lightweight frontend project, you do not need to compile or build anything.

### Quick Start
1. Clone this repository:
   ```bash
   git clone https://github.com/mustafa-Mlab/countdown.git
   cd countdown
   ```
2. Open `index.html` in any web browser:
   * **macOS**: `open index.html`
   * **Windows**: Double-click the file in Explorer.
   * **Linux**: `xdg-open index.html`

---

## ⚙️ Customization

### 1. Changing Target Dates
The dates are specified inside the `<script>` tag at the bottom of [index.html](file:///Users/mkhossain/Sites/themehuge/hugeaddons-widgets/countdown/index.html#L209-L221). You can modify them to match your event schedule:

```javascript
// Initialize countdowns with your custom target dates
const sections = document.querySelectorAll('.section');
const dates = [
  'Jul 15, 2026 23:59:59', // Date for Design 1
  'Jul 20, 2026 15:30:00', // Date for Design 2
  'Jul 23, 2026 08:15:00', // Date for Design 3
  'Jul 26, 2026 15:00:00', // Date for Design 4
  'Jul 31, 2026 07:30:00', // Date for Design 5
];

sections.forEach((section, index) => {
  startCountdown(section, dates[index]);
});
```

### 2. Modifying Background Images
To change the background image for **Design 2** or **Design 5**, locate the background property in [style.css](file:///Users/mkhossain/Sites/themehuge/hugeaddons-widgets/countdown/style.css) and replace the Unsplash image URL with your own:

*   **Design 2** background configuration: [style.css:L116](file:///Users/mkhossain/Sites/themehuge/hugeaddons-widgets/countdown/style.css#L116)
*   **Design 5** background configuration: [style.css:L349](file:///Users/mkhossain/Sites/themehuge/hugeaddons-widgets/countdown/style.css#L349)

---

## 📄 License

This project is licensed under the MIT License. Feel free to use and modify it for your personal or commercial projects.
