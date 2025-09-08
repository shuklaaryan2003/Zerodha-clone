# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a React-based frontend application that replicates the Zerodha trading platform's landing pages. The project is structured as a single-page application using React Router for navigation between different sections like Home, About, Products, Pricing, Support, and Signup.

## Development Commands

### Starting Development
```bash
cd frontend
npm start
```
Starts the development server on `http://localhost:3000` with hot reloading enabled.

### Building for Production
```bash
cd frontend
npm run build
```
Creates an optimized production build in the `build/` directory.

### Running Tests
```bash
cd frontend
npm test
```
Launches the test runner in interactive watch mode using Jest and React Testing Library.

### Installing Dependencies
```bash
cd frontend
npm install
```

## Architecture

### Project Structure
- **`frontend/`** - React application root
  - **`src/index.js`** - Application entry point with React Router setup
  - **`src/landing_page/`** - Main application components organized by page sections
    - **`home/`** - Homepage components (Hero, Awards, Stats, Pricing, Education)
    - **`about/`** - About page components (Hero, Team)
    - **`products/`** - Products page components with left/right sections and universe view
    - **`pricing/`** - Pricing page with brokerage information
    - **`support/`** - Support page with ticket creation and help sections  
    - **`signup/`** - User registration component
  - **`public/media/images/`** - Static assets including logos, hero images, and product screenshots

### Component Architecture
The application follows a page-based component organization where each route corresponds to a main page component that composes smaller, focused components:

- **Layout Components**: `Navbar.js` and `Footer.js` wrap all pages
- **Page Components**: Each page (HomePage, AboutPage, etc.) imports and composes section-specific components
- **Section Components**: Reusable components like `Hero`, `OpenAccount` used across multiple pages
- **Functional Components**: All components use React functional components with hooks

### Routing Structure
```
/ - HomePage (Hero, Awards, Stats, Pricing, Education, OpenAccount)
/signup - Signup page
/about - About page (Hero, Team)
/products - Products page (Hero, LeftSection, RightSection, Universe)
/pricing - Pricing page (Hero, Brokerage)
/support - Support page (Hero, CreateTicket)
* - 404 NotFound page
```

### Styling & UI Framework
- **Bootstrap 5.3.6** - Primary CSS framework loaded via CDN
- **Font Awesome** - Icon library included locally in `/public/font-awesome/`
- **Custom CSS** - Additional styles in `src/index.css` for navigation, support page, and component-specific styling

### Dependencies
- **React 19.1.0** with React DOM
- **React Router DOM 7.6.2** for client-side routing
- **React Testing Library** suite for component testing
- **React Scripts 5.0.1** for build tooling and development server

## Development Notes

### Asset Management
- Images are served from `public/media/images/` and referenced with relative paths like `media/images/logo.svg`
- The application expects a complete set of Zerodha branding assets including logos, product screenshots, and hero images

### Component Patterns
- Components use Bootstrap classes for responsive design
- Each page section is broken into focused, single-responsibility components
- Shared components like `OpenAccount` are reused across multiple pages
- Navigation uses React Router `Link` components instead of anchor tags

### Testing Setup
The project includes React Testing Library and Jest DOM for component testing, though no test files currently exist in the codebase.

## File Naming Conventions
- Component files use PascalCase (e.g., `HomePage.js`, `CreateTicket.js`)
- Page directories use lowercase (e.g., `home/`, `products/`, `support/`)
- All React components are exported as default exports
