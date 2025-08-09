# Overview

Bhumantra Vivah is a matrimonial web application specifically designed for the Bhumihar community. The platform enables users to create detailed profiles, browse potential matches, and connect through a credit-based contact system. Built as a full-stack application with React frontend and Express backend, it emphasizes cultural authenticity with Indian-themed UI design and traditional matrimonial features.

**Status:** Production-ready with complete authentication system, SMS integration, and deployment-ready configuration. Available for ZIP download and GitHub deployment.

# User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (August 2025)
- **Authentication Modal System**: Replaced separate auth pages with popup modal for seamless user experience
- **Country Code Integration**: Added India country dropdown with flag (🇮🇳) and +91 code, phone numbers stored with country extension
- **Streamlined Signup**: Removed email from signup (kept only in contact details), simplified to First Name, Last Name, Phone, Password
- **Enhanced Form Design**: Added icons, gradient buttons, stronger borders, improved contrast for better visibility
- **Password-Based Login**: Login uses phone number and password only, OTP verification only during first-time signup
- **Immutable Phone Numbers**: Phone numbers cannot be changed after signup as per requirements
- **Enhanced User Schema**: Added password, isVerified fields to users table for complete authentication flow
- **Indian Matrimonial Design**: Consistent saffron/golden gradient theme with improved shadows and depth
- **Authentication Variable Migration**: Updated all `isAuthenticated` references to use `user` object consistently
- **Fast2SMS Development Mode**: Console OTP logging fallback when SMS service requires payment
- **Authentication System Working**: Fixed ES6 import issues, phone number cleaning, and OTP verification flow - signup and login fully functional (August 9, 2025)
- **Password Visibility Toggle**: Added eye icon toggle for all password fields across the application
- **Consistent Button Styling**: Applied gradient saffron-to-golden styling to all primary buttons throughout the app

# System Architecture

## Frontend Architecture
- **React 18 with TypeScript**: Modern component-based architecture using hooks and functional components
- **Vite Build System**: Fast development server and optimized production builds
- **ShadCN UI + Tailwind CSS**: Comprehensive component library with custom Indian matrimonial theme (saffron, beige, cream colors)
- **TanStack React Query**: Server state management with caching, background updates, and error handling
- **Wouter Router**: Lightweight client-side routing for single-page application navigation
- **React Hook Form + Zod**: Form management with robust validation schemas

## Backend Architecture
- **Express.js with TypeScript**: RESTful API server with middleware-based request processing
- **Modular Route Organization**: Centralized route registration with separation of concerns
- **Custom Logging Middleware**: Request/response tracking with performance monitoring
- **Error Handling**: Global error middleware with standardized error responses

## Authentication & Authorization
- **OTP-Based Phone Authentication**: Complete phone number verification system using Fast2SMS
- **Session Management**: Express session-based authentication with PostgreSQL storage
- **Phone Number Primary ID**: Users authenticate exclusively with phone numbers and OTP codes
- **Protected Routes**: Session-based authentication guards for API endpoints

## Database Architecture
- **PostgreSQL with Drizzle ORM**: Type-safe database interactions with schema validation
- **Neon Serverless**: Cloud-hosted PostgreSQL with WebSocket connectivity
- **Schema-First Design**: Centralized schema definitions with automated type generation
- **Migration System**: Version-controlled database schema changes

## Core Data Models
- **Users**: Authentication and basic profile information
- **Profiles**: Detailed matrimonial information (age, education, occupation, preferences)
- **Credits System**: Daily credit allocation for profile interactions
- **Profile Views**: Tracking of profile interactions and contact revelations
- **Rejected Profiles**: User preference tracking to avoid showing unwanted matches

## Credit-Based Contact System
- **Daily Credit Allocation**: 10 credits per day with automatic daily reset
- **Tiered Pricing**: 1 credit for profile viewing, 2 credits for contact information reveal
- **Usage Tracking**: Comprehensive logging of credit expenditure and remaining balance
- **Contact Information**: Secure revelation of phone, WhatsApp, and email details

## UI/UX Design Patterns
- **Cultural Theme**: Indian matrimonial aesthetics with traditional color palette
- **Responsive Design**: Mobile-first approach with progressive enhancement
- **Component Reusability**: Modular UI components following atomic design principles
- **Accessibility**: ARIA-compliant components with keyboard navigation support

## State Management Strategy
- **Server State**: TanStack Query for API data with optimistic updates
- **Client State**: React hooks for local component state
- **Form State**: React Hook Form for complex form interactions
- **Authentication State**: Custom hook wrapping user session data

## Performance Optimizations
- **Code Splitting**: Vite-based lazy loading for route components
- **Image Optimization**: Dynamic profile image generation based on gender
- **Caching Strategy**: Query-based caching with stale-while-revalidate patterns
- **Bundle Optimization**: Tree shaking and minification for production builds

# External Dependencies

## Database & Storage
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database operations with migration support

## Authentication Services
- **Replit OIDC Provider**: OAuth2 authentication and user identity management
- **OpenID Client**: Standards-compliant OIDC client implementation

## UI Framework & Design
- **Radix UI Primitives**: Unstyled, accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework with custom design tokens
- **Lucide React**: Consistent icon library with React components
- **Google Fonts**: Playfair Display and Poppins for typography

## Development & Build Tools
- **Vite**: Fast build tool with hot module replacement
- **TypeScript**: Type safety across frontend and backend
- **ESLint & Prettier**: Code quality and formatting standards

## Runtime & Deployment
- **Node.js**: Server-side JavaScript runtime
- **Express.js**: Web application framework
- **WebSocket Support**: Real-time capabilities for database connections

## Form & Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Zod**: TypeScript-first schema validation
- **Hookform Resolvers**: Integration between form library and validation schemas

## Utility Libraries
- **Date-fns**: Modern date utility library
- **Class Variance Authority**: Type-safe CSS class composition
- **Memoizee**: Function memoization for performance optimization