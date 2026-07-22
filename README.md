# Hyphal Farms Website

Static website for Hyphal Farms, a mushroom cultivation and applied mycology platform based in Willacy County, Texas.

The site introduces the farm, communicates its broader research direction, and serves as the central web presence for a growing ecosystem of mushroom-focused projects.

- Live site: https://hyphalfarms.com/

## Status

- Current state: initial production website in active development
- Last updated: 2026-07-22
- Current format: single-page static website

## What this site does

- Introduces the cultivation and applied research platform
- Explains the relationship between farming, fungal genetics, and product development
- Presents current and future R&D focus areas
- Connects visitors to related projects and commercial applications
- Establishes a regional development narrative centered on Willacy County
- Creates a flexible foundation for future project, genetics, and farm-design pages

## Core focus areas

- Specialty mushroom cultivation
- Fungal genetics and culture development
- Sustainable food and nutrition
- Agricultural byproduct utilization
- Mycelium-based construction materials
- Biological filtration systems
- Fungal pest-control applications
- Bioremediation research
- Closed-loop and space-based biological systems

## Current projects

- Hyphal Health Co: https://hyphalhealth.com/
- The Hyphal Knot: https://thehyphalknot.com/

## Notable implementation details

- Custom single-page layout adapted from the AgriCulture Bootstrap template
- Brand palette aligned with the Hyphal Farms logo
- Enlarged header and footer logo presentation
- Three-part hero carousel with dedicated cultivation, food, and regional imagery
- Applied mycology and R&D sections supported by custom visual assets
- Responsive Swiper carousel for research focus areas
- Dark green icon styling and section accents
- Open Graph and Twitter social-sharing metadata
- Google Analytics 4 integration
- JSON-LD organization data
- Static architecture suitable for GitHub Pages

## Tech stack

- HTML
- CSS
- JavaScript
- Bootstrap 5
- Bootstrap Icons
- Swiper
- AOS
- GLightbox
- Google Analytics 4
- JSON-LD structured data

## Project structure

- `index.html` - primary single-page website
- `assets/css/main.css` - template styling and Hyphal Farms brand customization
- `assets/js/main.js` - navigation, animations, carousel initialization, and page behavior
- `assets/img/` - logo, favicon, social preview, hero imagery, farm imagery, and R&D assets
- `assets/vendor/` - Bootstrap, AOS, Swiper, GLightbox, and supporting libraries

## Image assets

- `logo.png` - primary logo
- `hero-1.png` - controlled cultivation
- `hero-2.png` - farm-to-fork and culinary mushrooms
- `hero-3.png` - Willacy County and South Texas landscape
- `farm.png` - cultivation infrastructure
- `research.png` - fungal culture and laboratory research
- `rd-1.png` - food and nutrition
- `rd-2.png` - mycelium construction materials
- `rd-3.png` - biological filtration
- `rd-4.png` - fungal pest-control research
- `rd-5.png` - bioremediation
- `rd-6.png` - closed-loop and space systems
- `health.png` - Hyphal Health project image
- `social.png` - social sharing preview
- `favicon.png` - browser favicon
- `apple-touch-icon.png` - mobile bookmark icon

## Hosting

- Static deployment
- GitHub Pages compatible
- Custom domain: `hyphalfarms.com`
- No server-side application or database required

## Performance notes

The website uses several large PNG assets and third-party front-end libraries. Image compression and optimized loading should remain part of ongoing maintenance.

Potential performance improvements include:

- Compressing large PNG files
- Converting photographic assets to WebP or AVIF
- Adding explicit image dimensions
- Lazy-loading below-the-fold images
- Initializing animations and sliders at `DOMContentLoaded`
- Removing unused vendor scripts from pages that do not require them

## Planned development

- Expand individual R&D programs into dedicated project pages
- Develop a fungal genetics and culture-library section
- Add a future urban farm design and modular cultivation section
- Add partnership, research, or contact pathways when needed
- Continue improving mobile presentation and asset performance

## Version tracker

### v0.1.0 - 2026-07-21

- Replace the original agriculture template content
- Establish the Hyphal Farms positioning and site architecture
- Add cultivation, research, project, and regional-development sections
- Add Hyphal Health and The Hyphal Knot links
- Configure SEO metadata, GA4, and structured data

### v0.1.1 - 2026-07-22

- Add custom logo, hero, farm, research, and R&D imagery
- Align image filenames with the final asset structure
- Increase header and footer logo sizing
- Unify the site palette around the logo's dark green
- Standardize icon colors and key interface accents
- Review HTML and JavaScript for structural and loading issues
- Add CSS-level performance and presentation refinements
```
