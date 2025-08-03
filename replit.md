# Overview

This is a modern Tetris game application built with React, TypeScript, and Express.js. The application features a full-stack architecture with a React frontend for the game interface and an Express backend for potential server-side functionality. The game includes classic Tetris mechanics with modern UI components, audio controls, and responsive design for both desktop and mobile devices.

# User Preferences

Preferred communication style: Simple, everyday language.
Language: Vietnamese for all UI text and user communications.
Game features: High-speed gameplay (up to 10x speed), visual aids like ghost piece for better gameplay experience.

# System Architecture

## Frontend Architecture

The frontend is built using **React 18** with **TypeScript** and follows a component-based architecture:

- **Build Tool**: Vite for fast development and optimized production builds
- **Styling**: Tailwind CSS with a comprehensive design system using CSS custom properties
- **State Management**: Zustand with subscribeWithSelector middleware for game state, audio controls, and tetris logic
- **UI Components**: Radix UI primitives with custom styling for accessibility and consistency
- **3D Graphics**: React Three Fiber ecosystem (@react-three/fiber, @react-three/drei, @react-three/postprocessing) for potential 3D enhancements
- **Responsive Design**: Mobile-first approach with touch controls and responsive layouts

## Backend Architecture

The backend uses **Express.js** with TypeScript in ESM module format:

- **Server Framework**: Express.js with middleware for JSON parsing, URL encoding, and request logging
- **Development Setup**: Hot reloading with tsx for development, esbuild for production bundling
- **Storage Interface**: Abstracted storage layer with in-memory implementation (MemStorage) that can be easily swapped for database persistence
- **API Structure**: RESTful API design with `/api` prefix for all endpoints
- **Error Handling**: Centralized error handling middleware with proper HTTP status codes

## Data Storage Solutions

The application uses a flexible storage approach:

- **Development Storage**: In-memory storage using Map data structures for user management
- **Database Schema**: Drizzle ORM configured for PostgreSQL with user table schema
- **Migration System**: Drizzle Kit for database schema migrations and management
- **Session Management**: Prepared for connect-pg-simple session storage (currently using in-memory)

## Game Architecture

The Tetris game logic is modular and well-structured:

- **Game State**: Zustand store managing game phase, board state, pieces, scoring, and timing
- **Tetromino System**: Complete tetromino definitions with rotation states and colors
- **Game Logic**: Separate modules for board manipulation, collision detection, line clearing, and scoring
- **Audio System**: Centralized audio management with mute controls and sound effect triggers
- **Canvas Rendering**: HTML5 Canvas for game board rendering with optimized drawing functions
- **Randomization**: Advanced 7-bag system with Fisher-Yates shuffle for fair piece distribution
- **Speed Control**: 8 speed levels from 0.5x to 10x maximum speed for extreme gameplay
- **Ghost Piece**: Visual prediction system showing where pieces will land with transparent overlay

## Authentication and Authorization

Basic authentication structure is prepared:

- **User Schema**: Drizzle schema with username/password fields and Zod validation
- **Storage Interface**: User creation and retrieval methods in the storage abstraction
- **Frontend Integration**: TanStack Query for API state management and caching

# External Dependencies

## Core Framework Dependencies
- **@neondatabase/serverless**: Neon database driver for PostgreSQL connections
- **drizzle-orm**: Type-safe ORM for database operations with PostgreSQL dialect
- **@tanstack/react-query**: Server state management and caching for API calls
- **zustand**: Lightweight state management for client-side application state

## UI and Styling Dependencies
- **@radix-ui/react-***: Comprehensive set of accessible UI primitives (accordion, dialog, dropdown, etc.)
- **tailwindcss**: Utility-first CSS framework with custom design tokens
- **class-variance-authority**: Type-safe variant API for component styling
- **@fontsource/inter**: Self-hosted Inter font for consistent typography

## 3D Graphics Dependencies
- **@react-three/fiber**: React renderer for Three.js
- **@react-three/drei**: Useful helpers and abstractions for React Three Fiber
- **@react-three/postprocessing**: Post-processing effects for enhanced visuals
- **vite-plugin-glsl**: GLSL shader support for custom graphics effects

## Development Dependencies
- **vite**: Fast build tool with HMR and optimized bundling
- **tsx**: TypeScript execution for development server
- **esbuild**: Fast JavaScript bundler for production builds
- **@replit/vite-plugin-runtime-error-modal**: Enhanced error reporting for development

## Audio and Media Support
The Vite configuration includes support for various media formats (GLTF, GLB, MP3, OGG, WAV) indicating planned multimedia features beyond the current implementation.