# Portfolio Website Template

A clean, modern portfolio website built with React, TypeScript, and Vite. This project is designed for developers, designers, and freelancers who want a polished online presence with a strong visual identity, responsive layout, and easy-to-customize sections.

## Overview

This portfolio template includes:

- A bold hero section with a strong personal brand message
- About section with experience and key metrics
- Services overview for design and development offerings
- Project gallery for featured work
- Contact call-to-action and footer with quick links
- Mobile-friendly responsive layout
- Smooth reveal animations and a lightweight, modern aesthetic

The project is structured as a reusable frontend template, making it easy to personalize with your own content, colors, images, and links.

## Live Demo

[View the live portfolio](https://aesthetic-marigold-bdc44a.netlify.app/) <!-- Replace with your Netlify deployment URL -->

## Preview

### Hero section

![Portfolio hero section](./frontend/src/assets/readme/img.jpg)

### Project showcase

![Portfolio work section](./frontend/src/assets/readme/img2.jpeg)

### Final desktop mockup

![Portfolio desktop preview](./frontend/src/assets/readme/img3.jpeg)

## Tech Stack

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Motion / Framer-style animation library
- React Icons
- React Router

## Project Structure

```text
portfolio/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   │   ├── images/
│   │   │   └── readme/
│   │   ├── components/
│   │   │   ├── About.tsx
│   │   │   ├── Footer.tsx
│   │   │   ├── Hero.tsx
│   │   │   ├── Navbar.tsx
│   │   │   ├── PageSkeleton.tsx
│   │   │   ├── ScrollReveal.tsx
│   │   │   ├── Services.tsx
│   │   │   └── Work.tsx
│   │   ├── pages/
│   │   │   └── Home.tsx
│   │   ├── routes/
│   │   │   └── AppRoutes.tsx
│   │   ├── services/
│   │   │   ├── navData.ts
│   │   │   ├── serviceData.ts
│   │   │   └── workData.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── index.html
├── README.md
└── .gitignore
```

## Features

### Responsive design
The layout adapts smoothly across mobile, tablet, and desktop screens, ensuring a polished experience on any device.

### Modern portfolio storytelling
The landing page is designed to present the developer's identity, skills, and projects in a clear visual flow.

### Easily editable content
Sections are split into reusable components and service/project data files, making it easy to swap in your own details.

### Lightweight frontend setup
Built with Vite for a fast development experience and efficient project build times.

## Getting Started

### Prerequisites

Before running the project, make sure you have:

- Node.js 18+ installed
- npm or another package manager available

### Installation

```bash
cd frontend
npm install
```

### Run locally

```bash
npm run dev
```

This starts the Vite development server. Open the local URL displayed in the terminal to view the portfolio in your browser.

### Production build

```bash
npm run build
```

This creates an optimized production build in the `dist` folder.

## Customization Guide

### Update personal information
Edit the following files to replace placeholder text:

- `frontend/src/components/Hero.tsx`
- `frontend/src/components/About.tsx`
- `frontend/src/components/Footer.tsx`
- `frontend/src/services/workData.ts`
- `frontend/src/services/serviceData.ts`

### Replace images
Add your own project and profile imagery in:

- `frontend/src/assets/images/`

### Change colors and styling
Adjust the design system and theme in:

- `frontend/src/index.css`
- component class names in the TSX files

## Recommended Next Steps

To turn this template into a personal portfolio, consider the following:

1. Replace placeholder text such as "Hi, I'm [Your Name]"
2. Add your real project data and descriptions
3. Upload your portrait, logo, and case-study images
4. Connect your social profiles and contact links
5. Deploy the site using Vercel, Netlify, or GitHub Pages

## Deployment

This project is configured for deployment to Netlify. The root-level `netlify.toml` configures Netlify to:

- Use `frontend/` as the application directory
- Run `npm run build`
- Publish the generated `frontend/dist/` directory
- Use Node.js 22 for the build environment
- Serve the app's entry page for unmatched routes, as needed by a React single-page app

To deploy:

1. Push the project to a Git provider supported by Netlify.
2. In Netlify, choose **Add new site** → **Import an existing project** and connect the repository.
3. Select the repository and production branch. Netlify will read the build settings from `netlify.toml`.
4. Choose **Deploy site**. Subsequent pushes to the production branch will trigger new deployments.

You can verify the production output locally from the frontend directory with:

```bash
npm run build
```

## License

This project is intended as a portfolio starter template and can be customized for personal or commercial use.

## Summary

This is a modern, elegant portfolio template suited for showcasing technical projects, freelance work, and personal branding. It offers a fast starting point with a strong visual identity and a clean structure that is easy to extend.

If you want, this portfolio can be further enhanced with:

- dark mode toggle
- blog/news section
- contact form integration
- animated skill cards
- downloadable resume button
