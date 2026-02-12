# 🏷️ Minimalist Fashion Image Slider

A high-end, responsive image slider inspired by modern e-commerce interfaces like H&M. This project focuses on a clean "less is more" aesthetic while maintaining robust functionality through vanilla JavaScript.



## 🎯 Project Overview
This slider was built as a practice project to master **DOM manipulation** and **CSS transitions**. It features a horizontal slide effect and an intelligent autoplay system that respects user interaction.

## ✨ Key Features
* **H&M Inspired UI:** Minimalist navigation arrows and a focus on high-quality imagery.
* **Dual Navigation:** Manual control via arrow buttons and a built-in autoplay feature.
* **Smart Autoplay:** The slider automatically transitions every 5 seconds but **pauses on hover**, allowing users to focus on a specific product.
* **Smooth Slide Effect:** Uses CSS `transform: translateX()` for high-performance hardware-accelerated transitions.
* **Hardcoded Integration:** Optimized for static site performance with images directly managed in the HTML structure.

## 🛠️ Technical Breakdown

### CSS Transition Logic
The sliding effect is achieved by wrapping images in a "track" and shifting its position:
```css
.slider-track {
  display: flex;
  transition: transform 0.6s ease-in-out;
}
