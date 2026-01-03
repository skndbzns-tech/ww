# Premier Hôte Website

## Overview
This is a static HTML website for Premier Hôte, a French property management and concierge service for short-term rentals (Airbnb, Booking, Abritel). The site was originally built with WordPress and Elementor.

## Project Structure
- `index.html` - Main landing page
- `index_1.html` - Additional page
- `server.py` - Python HTTP server for local development
- `*.css` - Stylesheets (Elementor, widgets, custom styles)
- `*.woff2` - Web fonts (Urbanist, custom fonts)
- `*.jpg`, `*.png`, `*.svg` - Images and assets

## Running Locally
The project uses a simple Python HTTP server:
```bash
python server.py
```
This serves the static files on port 5000.

## Deployment
Configured as a static site deployment serving from the root directory.

## Recent Changes
- 2026-01-03: Initial Replit setup - configured Python server and static deployment
