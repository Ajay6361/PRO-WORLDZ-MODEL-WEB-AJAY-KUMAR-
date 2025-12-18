# PRO WORLDZ Website

Welcome to the PRO WORLDZ website repository. This project is a modern, animated educational technology platform built with React, Vite, and Tailwind CSS.

## Features

- **Modern UI/UX**: White & Red professional theme with glassmorphism effects.
- **Animations**: Page transitions and scroll animations using Framer Motion.
- **Responsive**: Fully optimized for desktop, tablet, and mobile.
- **Authentication**: Integrated with Supabase (Login/Signup).
- **Pages**: Home, Courses, About Us, Contact, Login, Signup.

## Prerequisites

- Node.js (v18 or higher)
- npm

## Getting Started

1.  **Install Dependencies**

    ```bash
    npm install
    ```

2.  **Environment Setup**

    Create a `.env` file in the root directory and add your Supabase credentials (optional for UI demo, required for Auth):

    ```env
    VITE_SUPABASE_URL=your_supabase_url
    VITE_SUPABASE_KEY=your_supabase_anon_key
    ```

3.  **Run the Development Server**

    ```bash
    npm run dev
    ```

    Open your browser and navigate to: [http://localhost:5173](http://localhost:5173)

4.  **Build for Production**

    ```bash
    npm run build
    ```

## Project Structure

- `src/components`: Reusable UI components (Buttons, Cards, Navbar, etc.)
- `src/pages`: Main page views (Home, Courses, About, etc.)
- `src/lib`: Utility functions and Supabase configuration.

## Technologies

- React + Vite
- Tailwind CSS
- Framer Motion
- React Router DOM
- Lucide React
- Supabase
