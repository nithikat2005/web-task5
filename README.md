

TASK5:
# My Static GitHub Pages Website

This is a simple static portfolio website designed to be hosted for free using GitHub Pages. It demonstrates a basic web page structure with HTML, CSS styling, and minimal JavaScript for interactive behavior.

## Features

- Clean and modern design with a blue-themed header and styled buttons
- Responsive layout with a centered main content section and rounded corners
- Smooth fade-in animation effect on page load
- Navigation menu linking to typical portfolio site pages: Home, About, Projects, Contact
- Button with a click event triggering a fade effect to show a success message
- Simple email validation JavaScript function included (not integrated into UI)
- Footer with copyright notice and customizable text

## How to Use

1. **Deploy to GitHub Pages:**
   - Create a GitHub repository and push this code.
   - Enable GitHub Pages in the repository settings, selecting the branch and folder (usually `main` branch and root folder).
   - After a few minutes, your website will be live at `https://<your-github-username>.github.io/<repository-name>/`.

2. **Edit Content:**
   - Modify the HTML in the `main` section to update your portfolio info.
   - Customize the header navigation links or footer text as needed.
   - Adjust styles in the `<style>` section of the `<head>` to change the look and feel.

3. **Add More Features:**
   - Expand the site by creating the linked pages (about.html, projects.html, contact.html).
   - Enhance interactivity using JavaScript within the existing `<script>` tags.

## Code Overview

- `header` contains a website title and navigation menu.
- `main` contains a welcome message and a clickable button triggering `showMsg()` which updates an output paragraph with a fade animation.
- Basic CSS styles define layout, colors, button hover effects, and a `fadeIn` animation.
- The JavaScript `showMsg()` function animates text change on button click.
- The `validateEmail` function uses a regex pattern to validate email addresses (utility function not wired up to UI).
  
OUTPUT:
<img width="1690" height="836" alt="Screenshot 2025-11-22 210224" src="https://github.com/user-attachments/assets/2209132b-729d-49e1-a4b3-4d1971fceb45" />


