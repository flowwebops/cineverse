# CineVerse - Premium Movie Streaming UI 🎬

CineVerse is a modern, fully responsive static multi-page movie streaming platform UI. Built without any heavy frameworks using HTML5, CSS3, and Vanilla JavaScript. It features a cinematic dark mode, sleek glassmorphism design, interactive components (carousels, modals, accordions), and a premium user experience simulating a professional OTT entertainment service like Netflix or HBO Max.

## 🌟 Features

- **Multi-page Architecture**: Separate dedicated pages for Home, Movies, TV Shows, and Pricing/FAQ.
- **Cinematic Dark Theme**: Default immersive dark styling with "Cinema Red" accents.
- **Glassmorphism UI**: Beautiful frosted glass effects on pricing cards, modals, and sticky navigation.
- **Fully Responsive**: Adapts seamlessly from 4K desktop monitors down to mobile screens.
- **Interactive Elements**:
  - Horizontal drag-to-scroll movie carousels
  - Dynamic "Coming Soon" countdown timer
  - Sticky navigation with scroll progress bar
  - Expandable FAQ accordion
  - Smooth hover animations and tilt card effects

## 🛠️ Tech Stack

- **HTML5** (Semantic Structure & Accessibility)
- **CSS3** (Custom Variables, Flexbox, CSS Grid, Glassmorphism)
- **Vanilla JavaScript** (DOM manipulation, event listeners, timers)
- **FontAwesome** (Icons)
- **Google Fonts** (Poppins for headings & Inter for body text)

## 🚀 How to Run Locally

Since this is a completely static website, no complex build tools or backend servers are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/flowwebops/cineverse.git
   ```
2. Navigate to the project folder:
   ```bash
   cd cineverse
   ```
3. Simply double-click on `index.html` to open it in your default web browser.

*Optional:* If you have Node.js installed, you can run a local development server for testing JavaScript behaviors:
```bash
npx serve
```
Then open `http://localhost:3000` in your browser.

## 🖼️ File Structure

```text
cineverse/
│
├── index.html       # Homepage (Hero, Trending, Trailers)
├── movies.html      # Movies Library & Filtering
├── series.html      # TV Shows Library & Carousels
├── pricing.html     # Membership Plans, FAQ & Contact
│
├── style.css        # Global CSS styling & layout
├── script.js        # Vanilla JS logic
└── README.md        # Project documentation
```

## 📄 License
This project is open-source and available for educational or portfolio purposes.
