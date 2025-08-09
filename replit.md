# Georgian Point Restaurant Website

## Overview

This is a modern React-based restaurant website for Georgian Point, an authentic Georgian restaurant located in Baku, Azerbaijan. The application showcases traditional Georgian cuisine with a focus on user experience, featuring a single-page design with smooth scrolling navigation, menu displays, gallery, and contact information. The site is built with React, TypeScript, and modern UI components, fully configured for deployment on Vercel as a static website with complete multilingual support (Russian/English).

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development
- **Build Tool**: Vite for fast development and optimized production builds
- **Styling**: Tailwind CSS with custom Georgian-themed color palette and design system
- **UI Components**: Shadcn/ui component library built on Radix UI primitives for accessible, customizable components
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Font Integration**: Google Fonts (Playfair Display for headings, Inter for body text)

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules for consistency across the stack
- **Development**: tsx for running TypeScript directly in development
- **Production Build**: esbuild for fast, optimized backend bundling
- **API Structure**: RESTful API design with /api prefix for all endpoints

### Data Storage Solutions
- **Database**: PostgreSQL as the primary database
- **ORM**: Drizzle ORM for type-safe database queries and schema management
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **Migrations**: Drizzle Kit for database schema migrations and management
- **Fallback Storage**: In-memory storage implementation for development/testing

### Authentication and Authorization
- **Session Management**: Express sessions with PostgreSQL session store (connect-pg-simple)
- **User Schema**: Basic user model with username/password authentication
- **Storage Interface**: Abstracted storage layer supporting both in-memory and database implementations

### Development and Build System
- **Package Manager**: npm with lockfile for dependency consistency
- **Type Checking**: Strict TypeScript configuration across frontend, backend, and shared code
- **Path Mapping**: Absolute imports with @ aliases for cleaner import statements
- **Hot Reload**: Vite HMR for frontend, tsx watch mode for backend development
- **Code Organization**: Monorepo structure with client/, server/, and shared/ directories

### UI/UX Design Decisions
- **Design System**: Custom Georgian-themed color palette with CSS variables
- **Typography**: Serif fonts (Playfair Display) for elegance, sans-serif (Inter) for readability
- **Component Architecture**: Modular React components for each section (Hero, About, Menu, Gallery, Contact)
- **Responsive Design**: Mobile-first approach with Tailwind responsive utilities
- **Accessibility**: Radix UI primitives ensure WCAG compliance and keyboard navigation

### Performance Optimizations
- **Image Optimization**: Unsplash CDN for optimized image delivery
- **Bundle Splitting**: Vite automatic code splitting for optimal loading
- **Query Caching**: TanStack Query for efficient data fetching and caching
- **CSS Optimization**: Tailwind CSS purging for minimal bundle size

## External Dependencies

### Core Technologies
- **React Ecosystem**: React 18, React DOM, TypeScript, Vite
- **Backend**: Express.js, Node.js, tsx for development
- **Database**: PostgreSQL via Neon Database, Drizzle ORM, Drizzle Kit

### UI and Styling
- **Component Library**: Shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS, PostCSS, Autoprefixer
- **Icons**: Font Awesome (loaded via CDN)
- **Fonts**: Google Fonts (Playfair Display, Inter)

### Data Management
- **State Management**: TanStack React Query for server state
- **Form Handling**: React Hook Form with Hookform Resolvers
- **Validation**: Zod for schema validation, Drizzle-Zod for database schema validation

### Development Tools
- **Build Tools**: Vite, esbuild for production builds
- **Type Safety**: TypeScript with strict configuration
- **Development**: Replit-specific plugins for enhanced development experience

### External Services
- **Database Hosting**: Neon Database (serverless PostgreSQL)
- **Image CDN**: Unsplash for high-quality restaurant and food imagery
- **Font Delivery**: Google Fonts CDN
- **Icon Library**: Font Awesome CDN

### Utility Libraries
- **Styling Utilities**: clsx, tailwind-merge for conditional styling
- **Date Handling**: date-fns for date manipulation
- **Carousel**: Embla Carousel for image galleries
- **Command Interface**: cmdk for search and command functionality

## Deployment Configuration

### Vercel Deployment
The project is fully configured for seamless deployment on Vercel:

- **vercel.json**: Complete configuration for static site deployment
- **Build Command**: `vite build` optimized for static generation
- **Output Directory**: `dist/public` matching Vite build output
- **SPA Routing**: Configured redirects for single-page application behavior
- **Documentation**: Complete deployment instructions in README.md and deploy-instructions.md

### Key Features for Production
- **Multilingual Support**: Complete Russian/English translations throughout the site
- **Static Optimization**: No server dependencies, fully static website
- **SEO Ready**: Proper meta tags, semantic HTML structure
- **Mobile Optimized**: Responsive design with mobile-first approach
- **Performance**: Optimized bundle size and lazy loading