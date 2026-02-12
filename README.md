# 🏷️ Minimalist Fashion Image Slider

A high-end, responsive image slider inspired by modern e-commerce interfaces like H&M. This project focuses on a clean "less is more" aesthetic while maintaining robust functionality through vanilla JavaScript.

## 🖼️ Preview
![Project Screenshot](https://github.com/user-attachments/assets/2baa8cac-26d5-45b8-b454-aa7e35671bb4)

---

## 🎯 Project Overview
This slider was built as a practice project to master **DOM manipulation** and **CSS transitions**. It features a horizontal slide effect and an intelligent autoplay system that respects user interaction.

## ✨ Key Features
* **H&M Inspired UI:** Minimalist navigation arrows and a focus on high-quality imagery.
* **Dual Navigation:** Manual control via arrow buttons and a built-in autoplay feature.
* **Smart Autoplay:** The slider automatically transitions every 5 seconds but **pauses on hover**, allowing users to focus on a specific product.
* **Smooth Slide Effect:** Uses CSS `transform: translateX()` for high-performance hardware-accelerated transitions.
* **Hardcoded Integration:** Optimized for static site performance with images directly managed in the HTML structure.

## ⚡ Performance Optimization
To maintain the high-fashion aesthetic without slowing down the page, I focused on:
* **Hardware Acceleration:** Using `transform` instead of `left/margin` to ensure 60fps animations.
* **Aspect Ratio Consistency:** Ensuring all fashion assets maintain a uniform height to prevent layout shifts.

## 📂 File Structure
```text
├── assets/         # Folder for fashion photography and screenshots
├── index.html      # Structured with semantic HTML5
├── style.css       # Custom minimalist styling and animations
└── script.js       # Logic for navigation and autoplay/hover-pause
