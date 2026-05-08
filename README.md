## Problem Statement
1. Develop a Hamburger Menu for the mobile view of the Laundry Web App using only CSS (no JavaScript or Bootstrap).
2. Replicate a hover effect on the Hero Section's call-to-action button, causing it to increase in size and tilt.

## Description
This project implements a responsive landing page for a laundry service. 
- **Mobile Navigation:** On smaller screens (768px and below), the standard navigation links are replaced with a hamburger menu icon. Clicking the icon reveals a side menu sliding out from the right side.
- **Interactive Button:** The primary "Book a service today!" button includes a smooth CSS transform effect on hover to enhance user interactivity.

## Key Features & CSS Logic
* **Responsive Design:** Layout adapts to desktop, tablet, and mobile views using CSS Media Queries.
* **Pure CSS Interactive Menu:** The hamburger menu functions entirely without JavaScript. 
    * **Focus State Tracking:** The hamburger icon is wrapped in a `<button>` element. We use the `:focus` pseudo-class on this button to track clicks.
    * **Sibling Combinator:** When the button is focused (`.hamburger-btn:focus`), it targets the adjacent side menu using the general sibling combinator (`~`) to change its display property from `none` to `flex`.
* **Interactive Hero CTA (Transform/Hover):** The primary button uses CSS `transform: scale()` and `rotate()` combined with `transition` to smoothly increase in size and tilt upon hovering.

## How to Run the Project
1. Extract the downloaded `.zip` folder.
2. Ensure `index.html` and the `img` folder are in the same directory.
3. Double-click the `index.html` file to open it in your default web browser.
4. **Test the Mobile Menu:** Use your browser's Developer Tools (F12) to switch to a mobile viewport (width <= 768px). Click the hamburger icon to open the side menu.
5. **Test the Button Hover:** Hover your mouse over the "Book a service today!" button to see the scale and tilt animation.