# Aasim's Portfolio & Repository Explorer

A sleek, dark-themed personal portfolio and repository explorer built with HTML5, CSS3, and vanilla JavaScript.

## Features

- **Hero Section:** Introduction with a typewriter effect.
- **About Me:** Information about the developer.
- **Repository Explorer:** A custom web interface to browse the contents of this repository.
- **Projects:** Showcases key projects with links to source code.
- **Contact:** Social links and contact information.
- **Responsive Design:** Optimized for mobile, tablet, and desktop.

## How to Run

Since this is a static website, you can run it in two ways:

### Option 1: Open Directly in Browser
Simply locate the `index.html` file in your file explorer and double-click it (or right-click and select "Open with" followed by your preferred web browser).

### Option 2: Use a Local Development Server
For a better experience (handling local file paths and potential future API calls), you can use a simple development server.

**Using Python:**
If you have Python installed, run the following command in the project root:
```bash
python3 -m http.server 8000
```
Then open your browser and go to `http://localhost:8000`.

**Using Node.js (npx):**
If you have Node.js installed, you can use `serve`:
```bash
npx serve .
```

## Technologies Used
- HTML5
- CSS3 (Custom Dracula-inspired theme)
- JavaScript (Vanilla)
- Font Awesome (Icons)
- Playwright (For automated visual verification)
