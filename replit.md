# Overview

This is a modern anonymous chat application built as a real-time web application where users can connect with random strangers for text-based conversations. The application follows an Omegle-style chat pattern, automatically pairing users and allowing them to disconnect and find new partners at any time. It features a clean, dark-themed interface built with modern web technologies and real-time WebSocket communication.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client is built as a React single-page application using TypeScript and Vite as the build tool. The UI is constructed with shadcn/ui components (based on Radix UI primitives) and styled with Tailwind CSS using a dark theme. The application uses Wouter for lightweight client-side routing and TanStack Query for server state management.

The main chat interface is implemented as a single page component that handles WebSocket connections, message display, and user interactions. The design follows a mobile-first responsive approach with proper accessibility considerations through Radix UI primitives.

## Backend Architecture
The server is built with Express.js and TypeScript, serving both the static frontend assets and WebSocket functionality. The architecture separates concerns with:
- Route registration and HTTP middleware in the routes module
- WebSocket server handling real-time chat connections
- In-memory storage for user management (with interface for future database integration)
- Vite integration for development with hot module replacement

The WebSocket implementation uses a pairing system that matches waiting users automatically and manages connection states, message routing, and disconnection handling.

## Real-time Communication
WebSocket connections are established on the `/ws` path to avoid conflicts with Vite's HMR system. The message protocol supports various message types including text messages, typing indicators, connection/disconnection events, and system messages. Connection management includes automatic pairing of users, handling of partner disconnections, and proper cleanup of WebSocket resources.

## Data Storage
The application currently uses an in-memory storage system for user data, implemented with a clear interface that allows for easy migration to a persistent database. Drizzle ORM is configured for PostgreSQL integration, suggesting plans for future database implementation. The schema definitions in the shared module define the data structures for users, chat messages, and connection states.

## Development and Build System
The project uses a monorepo structure with shared TypeScript definitions between client and server. Vite handles frontend building and development server functionality, while esbuild compiles the server for production. The build process outputs both the bundled frontend assets and the server bundle for deployment.

# External Dependencies

## UI and Styling
- **Radix UI**: Provides accessible, unstyled UI primitives for all interactive components
- **Tailwind CSS**: Utility-first CSS framework for responsive styling with custom design tokens
- **shadcn/ui**: Pre-built component library combining Radix UI with Tailwind CSS
- **Lucide React**: Icon library for consistent iconography throughout the interface

## State Management and Data Fetching
- **TanStack Query**: Server state management and caching for API interactions
- **React Hook Form**: Form state management with validation support

## Real-time Communication
- **ws**: WebSocket library for real-time bidirectional communication between clients and server

## Database and ORM
- **Drizzle ORM**: Type-safe ORM configured for PostgreSQL integration
- **@neondatabase/serverless**: Serverless PostgreSQL driver for database connections

## Development Tools
- **Vite**: Frontend build tool and development server with React plugin
- **TypeScript**: Type safety across the entire application
- **ESBuild**: Fast JavaScript bundler for server-side code compilation

## Utility Libraries
- **date-fns**: Date manipulation and formatting utilities
- **clsx & class-variance-authority**: Utility libraries for conditional CSS class handling
- **nanoid**: URL-safe unique string ID generator