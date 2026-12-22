# QueryBase Help Center

A responsive help center landing page for a sample software product, built with plain HTML and CSS.

This project was completed as guided coursework in Front End Now (FEN), taught by Harry Ashton. The project concept and direction came from the course. This repository is a record of the fundamentals I practiced, not an original product design. Starter files and icons were also provided.

## Overview

The page has four parts:

- **Header:** a fixed bar with the product name and two buttons, "Submit a request" and "Sign in"
- **Search banner:** a heading and a search field
- **Topic cards:** six cards, each with an icon, title, short description, and link
- **Footer:** four columns of links

This is a front-end layout exercise. The search field, buttons, and links are placeholders and are not connected to any functionality.

## Built with

- HTML5
- CSS3 (Flexbox, gradients, transitions, and a media query)

There are no frameworks, dependencies, or build steps.

## Project structure

```
html-starter-project/
├── images/
│   ├── authentication.png
│   ├── billing.png
│   ├── branch.png
│   ├── manage.png
│   ├── organization.png
│   └── support.png
├── index.html     # Page content and structure
└── style.css      # All styles for the page
```

## Getting started

1. Clone or download this repository.
2. Open `index.html` in a web browser.

## How it works

### HTML

`index.html` uses the `header`, `main`, `section`, and `footer` elements to divide the page into meaningful regions. All six topic cards share the same markup pattern, so one set of styles covers every card.

### CSS

- **Naming:** Most classes follow a BEM-inspired pattern, such as `feature__title` and `footer__link`, which shows the component each style belongs to.
- **Page layout:** The `body` is a column flex container with a minimum height of `100vh`, and the main content grows to fill the free space. This keeps the footer at the bottom of the window even when there is little content.
- **Fixed header:** The header stays visible while scrolling. Because a fixed element is removed from the normal document flow, the main content has a top margin to keep it from sitting underneath.
- **Topic cards:** The cards use Flexbox with wrapping, so they move onto new rows as the screen narrows.
- **Small screens:** At 460px and below, a media query stacks the header contents and increases the top margin to match the taller header.

## What I practiced

- Structuring a page with semantic HTML
- Building layouts with Flexbox
- Naming classes consistently by component
- Offsetting page content for a fixed header
- Adapting a layout to small screens

## Possible directions for expansion

- Adding a visible or screen-reader label to the search field, which currently relies on placeholder text
- Increasing the color contrast of the "Sign in" button
- Applying `box-sizing: border-box` to the header so its padding does not push it wider than the screen
- Removing element styles that only repeat browser defaults
- Connecting the search field, buttons, and links to real pages or features
