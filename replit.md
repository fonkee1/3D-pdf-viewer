# 3D PDF Viewer

## Overview

A browser-based PDF viewer featuring a 3D lens effect with a Matrix-inspired visual theme. The application allows users to view PDF documents with an interactive magnification lens that provides a unique 3D viewing experience. Built as a single-page application using vanilla JavaScript with PDF.js for PDF rendering.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Single-page application**: The entire application is contained in a single `index.html` file with embedded CSS and JavaScript
- **No build process**: Uses CDN-hosted dependencies, eliminating the need for bundlers or build tools
- **Matrix theme**: Dark background (#000) with green (#0f0) accent colors creating a "Matrix" aesthetic

### PDF Rendering
- **PDF.js library**: Uses Mozilla's PDF.js (v3.11.174) loaded via CDN for parsing and rendering PDF documents
- **Web Worker**: PDF.js worker is configured via CDN to handle PDF processing off the main thread for better performance

### Styling Approach
- **Tailwind CSS**: Loaded via CDN for utility-first styling
- **Custom CSS**: Inline styles for Matrix theme-specific elements including custom scrollbars and drag states
- **Mobile-first responsive design**: Full mobile support with:
  - Hamburger menu with slide-in tools panel on mobile
  - Larger touch targets (48x48px minimum) for all buttons
  - Swipe left/right gestures for page navigation
  - Fixed bottom navigation bar with prev/next buttons
  - Matrix rain animation disabled on mobile for performance
  - Safe area inset handling for notched phones
  - Touch-action and tap-highlight optimizations

### 3D Lens Feature
- The core differentiating feature is a 3D lens effect for magnifying PDF content (implementation details in embedded JavaScript)
- Drag-and-drop interaction patterns supported via CSS transitions and transforms

## External Dependencies

### CDN-Hosted Libraries
| Dependency | Version | Purpose |
|------------|---------|---------|
| PDF.js | 3.11.174 | PDF parsing and rendering |
| PDF.js Worker | 3.11.174 | Background PDF processing |
| Tailwind CSS | Latest | Utility CSS framework |

### No Backend Required
- This is a client-side only application
- No server, database, or API dependencies
- PDFs are loaded and processed entirely in the browser