# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static HTML portfolio site for a back-end web developer. It's built with pure HTML/CSS and requires no build tools or dependencies. The site is optimized for fast loading and simple deployment.

## Commands

### Local Development
```powershell
# Preview the site locally
Start-Process index.html  # Opens in default browser
```

### File Operations
```powershell
# View the site structure
Get-ChildItem -Recurse -Name

# Edit main files
notepad index.html    # Main HTML file
notepad styles.css    # All styles in one file
```

### Asset Management
```powershell
# Add new assets to the assets directory
Copy-Item "path\to\image.png" "assets\"
```

## Architecture

### Project Structure
- **Single-page design**: All content sections (`hero`, `about`, `skills`, `projects`, `contact`) are in one HTML file
- **Inline navigation**: Uses anchor links (`#about`, `#skills`, etc.) for smooth scrolling
- **No build process**: Direct HTML/CSS with no preprocessing or bundling
- **Static deployment ready**: Can be deployed to any static hosting service

### Styling Architecture
- **CSS Custom Properties**: Color scheme and theming managed via CSS variables in `:root`
- **Component-based CSS**: Classes organized by component (`.hero`, `.card`, `.btn`, etc.)
- **Responsive design**: Mobile-first approach with media queries at 860px breakpoint
- **Grid layouts**: Uses CSS Grid for hero section and project cards

### Key Design Patterns
- **Dark theme**: Professional dark color scheme with blue/teal accents
- **Glassmorphism header**: Sticky header with backdrop blur and transparency
- **Card-based content**: Projects displayed in consistent card components
- **Button variants**: Primary gradient buttons and secondary outline buttons

### Content Structure
The site follows a standard portfolio layout:
1. **Hero section**: Introduction and primary CTAs
2. **About section**: Brief professional summary  
3. **Skills section**: Technical skills displayed as tags
4. **Projects section**: 3-column grid of project cards with tech stacks
5. **Contact section**: Contact methods and social links
6. **Footer**: Copyright with dynamic year

### Customization Points
When making updates:
- **Contact info**: Update email, GitHub, and LinkedIn links in the contact section
- **Projects**: Modify project cards with real project data and links
- **Skills**: Update the skills list to reflect current tech stack
- **Colors**: Modify CSS custom properties in `:root` for theme changes
- **Content**: All text content is in `index.html` with semantic HTML structure

### Performance Considerations
- **Single CSS file**: All styles consolidated for minimal HTTP requests
- **Preconnected fonts**: Google Fonts preconnected for faster loading
- **Optimized images**: Assets directory ready for properly sized images
- **Minimal JavaScript**: Only a small script for dynamic copyright year