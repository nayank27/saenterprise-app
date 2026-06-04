# S.A. Enterprises Redesign

A modern, high-performance website for **S.A. Enterprises**, built with React 19, TypeScript, and Tailwind CSS v4.

## 🚀 Quick Start (Windows)

Follow these steps to get the project running on your local machine.

### 1. Prerequisites
Before you begin, ensure you have the following installed on your Windows machine:

*   **Node.js**: Download and install the LTS version from [nodejs.org](https://nodejs.org/). (This includes `npm`).
*   **Git**: Download and install from [git-scm.com](https://git-scm.com/).
*   **Code Editor**: [Visual Studio Code](https://code.visualstudio.com/) is highly recommended.

### 2. Installation

1.  **Clone the Repository**:
    Open **PowerShell** or **Command Prompt** and run:
    ```bash
    git clone https://github.com/your-username/saenterprise-app.git
    cd saenterprise-app
    ```
    *(Alternatively, download the ZIP file and extract it, then `cd` into the folder).*

2.  **Install Dependencies**:
    ```bash
    npm install
    ```

3.  **Start Development Server**:
    ```bash
    npm run dev
    ```

4.  **View the App**:
    Once the command finishes, open your browser and go to:
    [http://localhost:5173](http://localhost:5173)

---

## 🛠 Tech Stack
*   **Frontend**: React 19 (TypeScript)
*   **Build Tool**: Vite 8
*   **Styling**: Tailwind CSS v4
*   **Routing**: React Router 7
*   **Animations**: Custom Reveal components + CSS Keyframes

## 📂 Project Structure
*   `src/pages`: Main page components (Home, About, Products, etc.).
*   `src/components`: Reusable UI elements (Navbar, Hero, Reveal).
*   `public/assets`: Static high-resolution images and branding assets.
*   `src/index.css`: Global styles and Tailwind v4 configuration.

## 📝 Available Scripts

*   `npm run dev`: Starts the local development server.
*   `npm run build`: Builds the project for production.
*   `npm run lint`: Runs ESLint to check for code quality issues.
*   `npm run preview`: Locally previews the production build.

---

## 🏗 Build & Deployment
To create a production-ready bundle, run:
```bash
npm run build
```
The output will be in the `dist/` folder, which can be deployed to platforms like Netlify, Vercel, or GitHub Pages.

---

## 🔍 File Structure & Customization Guide

Use this guide to understand where to make changes based on your goals:

### 1. Change Website Content (Text & Logic)
*   **`src/pages/`**: Contains the main pages (e.g., `Home.tsx`, `AboutPage.tsx`). Edit these to change the structure or text of specific pages.
*   **`src/components/`**: Contains reusable parts like `Navbar.tsx`, `Hero.tsx`, and `Products.tsx`. Change these to update elements that appear across multiple pages.
*   **`src/App.tsx`**: The main entry point for routing. Change this if you want to add new pages or change the URL structure.

### 2. Change Styling & Colors
*   **`src/index.css`**: The heart of the styling. Change this to update the primary colors (Primary Navy, Branding Gold), fonts, or global animations.
*   **Tailwind Classes**: Most styling is done directly in the `.tsx` files using Tailwind utility classes (e.g., `bg-navy`, `text-gold`).

### 3. Change Images & Assets
*   **`public/assets/`**: Store all high-resolution photos and product images here. Reference them in code using absolute paths like `/assets/image.png`.
*   **`public/favicon.svg`**: Replace this to change the browser tab icon.

### 4. Project Configuration
*   **`package.json`**: Lists dependencies and scripts. Change this if you need to add new libraries.
*   **`vite.config.ts`**: Configuration for the Vite build tool.
*   **`tsconfig.json`**: TypeScript configuration for the project.

---

