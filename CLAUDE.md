# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Astro.js v5.13.5 project configured for static site generation. The project follows Astro's file-based routing system and component architecture. It's currently in a minimal state with default templates removed, ready for custom development.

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
- `src/components/` - Reusable Astro components
- `src/assets/` - Build-time assets processed by Astro
- `public/` - Static assets served directly (images, fonts, etc.)

### Key Patterns
- **Layout System**: Pages use `Layout.astro` with slot-based content injection
- **Component Architecture**: Astro components (`.astro` files) with frontmatter for logic
- **TypeScript**: Strict TypeScript configuration extending Astro's defaults
- **Static Generation**: Optimized for static site output by default

## Configuration Files

- `astro.config.mjs` - Main Astro configuration
- `tsconfig.json` - TypeScript configuration (extends Astro's strict preset)
- `package.json` - Project manifest with ES modules enabled

## Current State

This is a fresh Astro project with minimal content:
- Basic Layout component in `src/layouts/Layout.astro`
- Empty homepage at `src/pages/index.astro`
- No additional integrations or custom configurations

The project is ready for feature development and would benefit from adding components, content, and potentially integrations like Tailwind CSS, React, or other Astro integrations as needed.