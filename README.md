# Brandon Davis: Personal Website

**Live site: [www.brandonwdavis.com](https://www.brandonwdavis.com)**

I made this site to share a bit more about me and my work as a product manager than you'd find on my LinkedIn profile.

## Features

- **Expandable roles:** open any role to see what I did there, including results, a short summary, and related skills
- **Light and dark mode:** switch with the button in the navigation, and the site remembers your choice
- **[Product Roadmap demo](https://www.brandonwdavis.com/roadmap/):** an interactive roadmap tool with sample data; edits are saved only in the visitor's browser. Its code is in [its own repository](https://github.com/brandonwdavis/product-roadmap).
- **Linked logos:** select a company, school, or certification logo to visit its website
- **Resume:** view or download it from the Experience section
- **Responsive layout:** adapts to phones, tablets, and desktops

## How it was built

- **HTML, CSS, and JavaScript:** no frameworks or build step; the site is a single `index.html`
- **[Claude](https://claude.com):** used to build the site and make updates to it
- **GitHub:** version control, with updates made through branches and pull requests
- **Vercel:** hosting
- **Google Analytics:** basic usage stats, such as which roles get opened
- **Google Fonts:** Inter and JetBrains Mono

## Project structure

```
├── index.html                    # Page content, styles, and scripts
├── vercel.json                   # Hosting settings (shows the roadmap project at /roadmap/)
└── assets/
    ├── Brandon_Davis_Resume.pdf
    └── images/                   # Headshot, logos, browser icon, and project screenshot
```

To run it locally, download the repository and open `index.html` in a browser.

## Connect

- [LinkedIn](https://www.linkedin.com/in/brandonwdavis10)
- [GitHub](https://github.com/brandonwdavis)
