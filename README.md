# Dubai City Guide

A responsive, front-end city guide website built with HTML5, CSS3 and vanilla JavaScript. It is designed to be opened and edited in Visual Studio Code.

## Project structure

```text
Dubai_City_Guide/
├── index.html
├── attractions.html
├── favourites.html
├── about.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── burj-khalifa.jpg
│   ├── dubai-mall.jpg
│   ├── palm-jumeirah.jpg
│   ├── burj-al-arab.jpg
│   ├── dubai-fountain.jpg
│   └── dubai-marina.jpg
├── evidence/
└── README.md
```

## Open in Visual Studio Code

1. Extract `Dubai_City_Guide.zip`.
2. Open Visual Studio Code.
3. Choose **File → Open Folder** and select the extracted `Dubai_City_Guide` folder.
4. Open `index.html`.
5. To preview, use a local preview extension if you have one, or open `index.html` in your browser. The website uses no build step or package installation.

## Features

- Six Dubai attraction cards, each with a matching local image.
- Search by attraction name and keyword.
- Filter by attraction category.
- View details in an accessible dialog.
- Add and remove favourites.
- Favourites are stored in browser `localStorage`, so they remain after refreshing in the same browser.
- A dynamically updated favourites count.
- Responsive navigation for smaller screens.
- Contact form validation using JavaScript.
- Semantic HTML, image alternative text, visible focus styles and reduced-motion support.
- Basic page metadata and descriptions.

## Technologies

- HTML5 for semantic page structure.
- CSS3 for mobile-first responsive layout, Grid, Flexbox, hover and focus states.
- Vanilla JavaScript for DOM events, filtering, the details dialog, form validation and localStorage.

No frameworks, libraries, backend or external image service are required.

## Important notes

- The contact form is a front-end demonstration. It validates the fields and displays a confirmation but does not email or store submissions on a server.
- Attraction information is introductory. Check official attraction websites for current ticket prices, opening hours and visitor requirements.
- The six image files are included locally in `images/` so the site does not need to fetch attraction images from an external website.

## Suggested testing checklist

- [ ] Open every navigation link.
- [ ] Search for “Burj” and check the results.
- [ ] Filter by “Landmarks” and other categories.
- [ ] Open a View details dialog and close it.
- [ ] Save an attraction, refresh, and check the favourites page.
- [ ] Remove a favourite and confirm the count updates.
- [ ] Submit the contact form empty and check validation.
- [ ] Submit valid sample details and check the confirmation.
- [ ] Test the layout at desktop, tablet and mobile widths.
- [ ] Run Chrome Lighthouse and save genuine before/after evidence screenshots in `evidence/`.

## Academic note

Use this project as a learning starting point. Read through the HTML, CSS and JavaScript, personalise the design and content, test it yourself, and make sure you can explain each feature and design decision in your own presentation.
