# 3D Website Using Spline

A modern landing page project that combines HTML, CSS, and a 3D object rendered with the Spline viewer. The design emphasizes a sleek futuristic look with a dark theme, gradient effects, glowing accents, and a bold call-to-action layout.

## Overview

This repository contains a single-page website inspired by premium SaaS and product landing pages. It uses a static HTML structure with custom CSS styling and embeds a 3D model from Spline to create a more immersive and visually engaging hero section.

The page includes:
- a top navigation bar
- a brand/logo area
- a featured hero text section
- action buttons for documentation and sign-up
- a glowing background effect
- a 3D product preview using Spline

## Live Demo

Open the project locally in a browser to view the landing page.

## Features

- 3D interactive model integration using Spline
- Responsive dark-themed landing page
- Futuristic UI with layered gradients and glowing effects
- Clean navigation and hero layout
- Static HTML/CSS implementation without a framework
- Lightweight and easy to customize

## Tech Stack

- HTML5
- CSS3
- Spline Viewer
- JavaScript (loaded via CDN for the 3D viewer)

## Project Structure

```bash
3D-website-using-spline/
├── LICENSE
├── README.md
└── Spline/
    ├── gradient.png
    ├── index.html
    └── style.css
```

## Files Explained

### `Spline/index.html`
Contains the basic structure of the landing page, including:
- the page header and navigation
- hero content and CTA buttons
- the embedded `spline-viewer` element
- the Spline viewer script import

### `Spline/style.css`
Contains the visual styling for the page, including:
- dark background theme
- typography and spacing
- gradient highlight effects
- neon/glow styling
- button design and layout arrangement

### `Spline/gradient.png`
Background image used to create a soft glowing effect behind the content.

## How to Run

Because this is a static website, you can open the HTML file directly in a browser, or serve it locally.

### Option 1: Open directly
Open:

```bash
Spline/index.html
```

### Option 2: Run a local server
From the project root, use:

```bash
cd 3D-website-using-spline
python -m http.server 8000
```

Then open the following URL in your browser:

```bash
http://localhost:8000/Spline/
```

## Customization

You can easily modify the project to suit your own brand or concept:

- change the logo text from `MCODE`
- update hero heading and description text
- replace the Spline asset URL with your own design
- adjust colors, spacing, and animations in `style.css`
- swap the background image or create new gradient effects

## Spline Integration

The website uses the official Spline viewer script:

```html
<script type="module" src="https://unpkg.com/@splinetool/viewer@latest/build/spline-viewer.js"></script>
```

And embeds the 3D model with:

```html
<spline-viewer class="robot-3d" url="https://prod.spline.design/1dcxapFMBHoCIfHs/scene.splinecode"></spline-viewer>
```

This allows a 3D element to be displayed directly within the webpage.

## Notes

This project is designed as a small front-end experimentation or landing page concept, rather than a full React or production app. It is a lightweight demonstration of how to combine static web design with interactive 3D content.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

Created by Einstein023.

## Contribution

Contributions, suggestions, and improvements are welcome. If you want to improve the design, add more sections, or integrate a different 3D model, feel free to open an issue or submit a pull request.
