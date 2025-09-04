# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Astro.js v5.13.5 project for **Inventure Recruitment**, a recruitment services website. The project is configured for static site generation and follows Astro's file-based routing system and component architecture. The site features a modern landing page design with multiple sections showcasing recruitment services, benefits, and social proof.

## Development Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start development server on localhost:4321 |
| `npm run build` | Build production site to ./dist/ |
| `npm run preview` | Preview the built site locally |
| `npm run astro check` | Run TypeScript checking |
| `npm run astro add [integration]` | Add Astro integrations |

## Architecture

### File Structure
- `src/pages/` - File-based routing (`.astro`, `.md`, `.js` files become routes)
- `src/layouts/` - Reusable page layouts using Astro's slot system
  - `Layout.astro` - Main page layout with header, footer, and global styles
- `src/components/` - Reusable Astro components (8 components total)
  - `SiteHeader.astro` - Navigation header with logo and menu
  - `SiteFooter.astro` - Site footer with links and contact info
  - `HeroSection.astro` - Main landing page hero section
  - `FeaturesSection.astro` - Features showcase section
  - `HowItWorksSection.astro` - Process explanation section
  - `BenefitsSection.astro` - Benefits and value proposition
  - `SocialProofSection.astro` - Testimonials and social proof
  - `CTASection.astro` - Call-to-action section
- `src/styles/` - Global CSS styles
- `src/assets/` - Build-time assets processed by Astro
- `public/` - Static assets served directly (images, fonts, etc.)

### Key Patterns
- **Layout System**: Pages use `Layout.astro` with slot-based content injection, includes header/footer
- **Component Architecture**: Astro components (`.astro` files) with frontmatter for logic
- **Section-based Design**: Landing page composed of distinct sections with navigation anchors (#home, #features, #how-it-works, #benefits, #testimonials)
- **Typography**: Inter font family loaded from Google Fonts with variable weight support
- **Styling**: Global CSS with scoped component styles
- **TypeScript**: Strict TypeScript configuration extending Astro's defaults
- **Static Generation**: Optimized for static site output by default

## Configuration Files

- `astro.config.mjs` - Main Astro configuration
- `tsconfig.json` - TypeScript configuration (extends Astro's strict preset)
- `package.json` - Project manifest with ES modules enabled

## Current State

This is a fully structured recruitment website with:
- Complete Layout system with responsive header and footer
- Multi-section landing page at `src/pages/index.astro` with 6 main sections:
  - Hero section with main value proposition
  - Features section highlighting key services
  - How It Works process explanation
  - Benefits section with value propositions
  - Social proof with testimonials
  - Call-to-action section
- 8 reusable Astro components for different page sections
- Global styling with Inter font integration
- Clean, minimal Astro configuration ready for additional integrations

The project has a solid foundation and is ready for content refinement, additional pages, or integration enhancements like form handling, CMS integration, or additional Astro integrations as needed.