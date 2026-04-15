# GSAP Scroll Animation Experience

A visually rich, scroll-driven landing page built with **HTML, CSS, JavaScript, GSAP, and ScrollTrigger**.  
This project creates an immersive storytelling effect where different scene elements move, fade, and transform as the user scrolls through the page.

The animation uses layered SVG graphics, parallax-style motion, transitions between day and night scenes, birds, bats, stars, and smooth timeline-based effects to produce a highly dynamic user experience.

---

## Badges

![HTML](https://img.shields.io/badge/HTML5-HTML5?style=for-the-badge&logo=html5&logoColor=white&color=E34F26)
![CSS](https://img.shields.io/badge/CSS3-CSS3?style=for-the-badge&logo=css3&logoColor=white&color=1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-JS?style=for-the-badge&logo=javascript&logoColor=black&color=F7DF1E)
![GSAP](https://img.shields.io/badge/GSAP-Animation-88CE02?style=for-the-badge)
![ScrollTrigger](https://img.shields.io/badge/ScrollTrigger-Enabled-blue?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Responsive-Yes-2ea44f?style=for-the-badge)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Animation Flow](#animation-flow)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Code Breakdown](#code-breakdown)
- [Customization](#customization)
- [Future Improvements](#future-improvements)
- [Browser Support](#browser-support)
- [License](#license)
- [Author](#author)

---

## Overview

This project is a scroll-based animated web experience built with **GSAP** and **ScrollTrigger**.  
As the user scrolls, multiple SVG elements animate across the screen, including clouds, sun, birds, bats, stars, and scene transitions.

The effect is designed to feel cinematic and interactive, making it suitable for creative landing pages, storytelling websites, and advanced front-end animation practice.

---

## Features

- Scroll-driven scene animations.
- Smooth GSAP timelines.
- SVG-based visual storytelling.
- Parallax-style movement.
- Day-to-night scene transitions.
- Animated clouds, birds, bats, and stars.
- Responsive mobile adjustments.
- Clean animation structure using `ScrollTrigger`.

---

## How It Works

The page uses a fixed SVG scene layered above the content. A tall invisible scroll area creates enough space to drive the animation. As the user scrolls, GSAP timelines update the position, opacity, scale, and attributes of different SVG elements.

The animation is split into different scenes:
- **Scene 1:** Intro motion with clouds, titles, and bird movement.
- **Scene 2:** Additional text and bat animation.
- **Scene 3:** Night scene transition with stars and footer reveal.

---

## Animation Flow

```text
User scrolls
    ↓
ScrollTrigger detects scroll position
    ↓
GSAP timeline updates scene elements
    ↓
SVG objects move, fade, scale, or change color
    ↓
A smooth storytelling animation is displayed
```

---

## Project Structure

```text
project-folder/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/Eugenes254/your-repo-name.git
cd your-repo-name
```

### Open the project

Open `index.html` in your browser.

### GSAP CDN

If you are using CDN links, ensure GSAP and ScrollTrigger are included in your HTML file.

---

## Usage

1. Open the project in a browser.
2. Scroll down the page.
3. Watch the SVG scene animate step by step.
4. Observe how the environment changes from day to night.

---

## Code Breakdown

### HTML

The HTML should contain:
- The main wrapper.
- The fixed SVG scene.
- The scroll element that creates page height.
- Text, icons, and animated scene layers.

### CSS

The CSS controls:
- Full-screen SVG placement.
- Fixed positioning for the animation layer.
- The tall scroll area.
- Button styling.
- Mobile responsiveness.

### JavaScript

The JavaScript uses:
- `gsap.registerPlugin(ScrollTrigger)`
- Multiple timelines for different scenes.
- `gsap.set()` for initial states.
- `ScrollTrigger.create()` for scroll-linked animations.
- `fromTo()` and `to()` transitions for smooth movement.

---

## Key Animation Sections

### Scene 1
The first scene moves the title letters, clouds, info text, and bird animation to create a strong opening effect.

### Scene 2
The second scene reveals new text elements and introduces bats for a darker atmosphere.

### Scene 3
The final scene transitions into a night sky, with stars appearing and footer elements fading in.

---

## Customization

You can personalize this project by:
- Changing the SVG artwork.
- Adjusting the scroll speed.
- Modifying cloud, bird, and star movement values.
- Updating colors for day/night transitions.
- Replacing the text content with your own story.

---

## Future Improvements

Here are some possible upgrades:
- Add smoother mobile optimization.
- Introduce more realistic parallax layers.
- Add audio effects.
- Add a loading screen.
- Improve accessibility with reduced-motion support.
- Add a progress indicator for scroll position.

---

## Browser Support

This project works best in modern browsers that support:
- GSAP.
- ScrollTrigger.
- SVG animation.
- CSS `position: fixed`.
- `clipPath` and SVG attribute animation.

---

## License

All Rights Reserved © 2026 Eugene Mwangi

---

## Author

**Eugene Mwangi**

- Instagram: [eug.enedev](https://www.instagram.com/eug.enedev)
- GitHub: [Eugenes254](https://github.com/Eugenes254)
- Email: [eugenekamau0@gmail.com](mailto:eugenekamau0@gmail.com)

---

**CodeWithEugene**
