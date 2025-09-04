# Inventure Recruitment

A modern recruitment platform website built with Astro.js. Features a comprehensive landing page showcasing a revolutionary recruitment model that combines revenue sharing, marketing engine, broker community, and AI-driven learning platform.

## 🚀 Project Structure

```text
/
├── public/
│   └── favicon.svg
├── src/
│   ├── assets/          # Build-time assets
│   ├── components/      # Reusable Astro components
│   │   ├── BenefitsSection.astro    # Benefits and value propositions
│   │   ├── CTASection.astro         # Call-to-action section
│   │   ├── FeaturesSection.astro    # Key features showcase
│   │   ├── HeroSection.astro        # Main hero section
│   │   ├── HowItWorksSection.astro  # Process explanation
│   │   ├── SiteFooter.astro         # Footer with links
│   │   ├── SiteHeader.astro         # Navigation header
│   │   └── SocialProofSection.astro # Testimonials
│   ├── layouts/
│   │   └── Layout.astro # Base HTML layout with header/footer
│   ├── pages/
│   │   └── index.astro  # Multi-section landing page
│   └── styles/
│       └── global.css   # Global styles
├── astro.config.mjs     # Astro configuration
├── tsconfig.json        # TypeScript configuration
└── package.json
```

## ✨ Features

- **Multi-section Landing Page**: Complete recruitment platform showcase with:
  - Hero section with compelling value proposition
  - Features highlight of key services
  - Step-by-step process explanation
  - Benefits and competitive advantages
  - Social proof and testimonials
  - Strong call-to-action sections

- **Modern Design**: Clean, responsive layout with Inter typography
- **Component Architecture**: 8 reusable Astro components for easy maintenance
- **Navigation**: Section-based navigation with anchor links
- **Performance**: Static site generation for optimal loading speeds

## 🛠️ Technology Stack

- **Astro.js v5.13.5** - Static site generator with component islands
- **TypeScript** - Type-safe development with strict configuration
- **CSS** - Global styles with component-scoped styling
- **Google Fonts** - Inter font family with variable weight support
- **Modern Web Standards** - ES modules, semantic HTML, responsive design

## 🏁 Getting Started

1. Install dependencies:
   ```sh
   npm install
   ```

2. Start the development server:
   ```sh
   npm run dev
   ```

3. Open [http://localhost:4321](http://localhost:4321) in your browser to view the recruitment platform

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 🚀 Deployment

This project is optimized for static site deployment and can be deployed to:

- **Vercel** - Zero-config deployment for Astro projects
- **Netlify** - Static site hosting with continuous deployment
- **GitHub Pages** - Free hosting for static sites
- **Any CDN** - Deploy the `./dist/` folder after running `npm run build`

## 📚 Learn More

- [Astro Documentation](https://docs.astro.build) - Learn about Astro features and API
- [Astro Discord](https://astro.build/chat) - Join the Astro community
- [TypeScript Handbook](https://www.typescriptlang.org/docs/) - TypeScript documentation