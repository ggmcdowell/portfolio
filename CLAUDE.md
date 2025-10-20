# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a minimalist game developer portfolio website showcasing work through full-screen images with smooth scrolling and lazy loading. Built with vanilla JavaScript using modern browser features - no framework dependencies.

**Current Status:** 122 portfolio sections featuring game development work including Unity projects, ZBrush sculpts, World of Warcraft assets, and environment design.

## Architecture

### Core Components

**Lazy Loading System** (script.js:18-55)
- Intersection Observer monitors image visibility with 100px rootMargin for preloading
- Two-stage loading: placeholder spinner → image load → fade-in animation
- Preloads next image when current section reaches 50% visibility threshold (script.js:70-78)
- First image bypasses lazy loading for immediate visual impact (script.js:120-127)

**Navigation & Scrolling**
- CSS scroll-snap for precise full-screen section alignment (style.css:9)
- Indicator dots generated dynamically from sections array (script.js:7-13)
- Dual observation system:
  - Image observer for lazy loading (rootMargin: 100px)
  - Section observer for visibility tracking (threshold: 0.5)
- Debounced scroll handler with 50ms timeout for indicator updates (script.js:105-118)
- Click-to-navigate dot indicators with smooth scrolling (script.js:99-103)

**Visual Hierarchy**
- Fixed header positioning (60px left, 40px top)
- Right-side scroll indicators (60px right, vertically centered)
- Bottom-left project metadata overlay with slide-up animation on visibility
- Gradient overlay for text legibility (style.css:157-170)

### State Management
- `currentSection` tracks active viewport section
- `visible` class triggers overlay animations
- `loaded` class controls image fade-in
- `active` class highlights current dot indicator

## Development Commands

No build process - open `index.html` directly in browser for development.

## Adding Portfolio Items

1. Add image to `images/` folder
2. Insert new section in index.html before closing `</main>` tag:
   ```html
   <section class="portfolio-section" data-index="X">
       <img data-src="images/your-image.jpg" alt="Project Name" class="portfolio-image">
       <div class="image-overlay">
           <h2 class="project-title">Project Name</h2>
           <p class="project-description">Brief description</p>
       </div>
   </section>
   ```
3. Update `data-index` to next sequential number (currently 0-121)
4. **Note:** Indicator dots are automatically generated - no manual addition needed

## Responsive Behavior

- Ultra-wide displays (21:9+): Images scale to 95vw max width
- Portrait screens (3:4): Images scale to 90vh max height
- Mobile (<768px): Reduced padding from 60px to 30px, smaller title font

## Performance Considerations

- Images should be optimized to under 500KB each
- Lazy loading reduces initial page load
- Preloading next image ensures smooth transitions
- CSS containment via object-fit prevents layout shifts

## Deployment

GitHub Pages ready - commit to main branch root, enable Pages from repository settings.