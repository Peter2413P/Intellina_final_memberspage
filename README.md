# 🎬 INTELLINA 2K26 - Stranger Things Edition

**A National-Level Tech Fest by the Department of Artificial Intelligence & Data Science**

Welcome to the official repository for the **Intellina 2K26** website. This project features a unique **Dual Reality** interface inspired by *Stranger Things*, allowing users to flip between the "Real World" and the "Upside Down" using an interactive D20 die.

---

## 🚀 Key Features

*   **Dual Reality Interface:** Click the D20 die to toggle between the "Real World" (Red/Professional) and the "Upside Down" (Blue/Spooky).
*   **Interactive D20:** A fully 3D CSS-animated die that rolls and triggers world transitions.
*   **Holographic Member Cards:** 3D flip cards with neon glassmorphism effects, displaying member details and social links.
*   **Particle Effects:** Interactive ash particles and snow effects that react to mouse movement.
*   **Smooth Animations:** Scroll-triggered fade-ins and seamless smooth scrolling.
*   **Responsive Design:** Fully optimized for mobile, tablet, and desktop.

---

## 🛠️ Tech Stack

*   **React** (Create React App)
*   **CSS3 Variables** (for dynamic theming)
*   **Intersection Observer** (for scroll animations)
*   **Canvas API** (for particle effects)

---

## 📂 Project Structure

The project has been organized for clarity. Here is the key structure for the Members page:

### 1. Components (`src/components/members/`)
All UI elements and logic are grouped here:
*   **`ui/`**: Core interface elements.
    *   `D20/`: The interactive die.
    *   `StrangerTitle/`: The glowing main title component.
*   **`cards/`**: Member display components.
    *   `FlipCard/`: The 3D card component showing profile info.
*   **`effects/`**: Visual effects.
    *   `ScrollReveal/`: Wrapper for scroll animations.
    *   `AshParticles/`: Upside-down particle background.
    *   `SplashCursor/`: Fluid cursor effect.
    *   `GlobalEffects/`: Shared overlay effects (LightRays, LaserFlow).

### 2. Assets (`public/assets/members/`)
*   **`profiles/`**: Stores all member profile photos.
    *   *Naming Convention:* `NAME.jpg` or `NAME.jpeg` (e.g., `RANJITH.jpeg`).

---

## 💻 Getting Started

### 1️⃣ Clone & Install
```bash
git clone https://github.com/Deepitha123/intellina_website.git
cd intellina_website
npm install
```

### 2️⃣ Run Development Server
```bash
npm start
```
Runs on [http://localhost:3000](http://localhost:3000).

---

## 📝 How to Customize

### Adding/Editing Members
1.  Open `src/pages/members/Members.js`.
2.  Locate the data arrays: `hod`, `staffAdvisors`, `coordinators`, or `committeeMembers`.
3.  Add or edit a member object:
    ```javascript
    {
        name: "MEMBER NAME",
        role: "POSITION",
        description: "Short bio...",
        photo: "/assets/members/profiles/YOUR_PHOTO.jpg",
        email: "email@cit.edu.in",
        phone: "+91 98765 43210",
        linkedin: "LINKEDIN_URL"
    }
    ```

### Changing Profile Photos
1.  Add the new image to `public/assets/members/profiles/`.
2.  Update the `photo` path in `Members.js` to match the new filename.

### Modifying Colors
*   **Themes:** Edit `src/pages/members/members.css`.
    *   Real World colors are under `:root`.
    *   Upside Down colors are under `body.upside-down-active`.
*   **Card Styles:** Edit `src/components/members/cards/FlipCard/FlipCard.css`.

---

## ✨ Credits
Developed by the Intellina Web Team.
Dept of AI & DS, CIT.
