# Minimal Blog Card | devChallenges

<div align="center">
   Solution for a challenge <a href="https://devchallenges.io/challenge/minimal-blog-card" target="_blank">Minimal Blog Card</a> from <a href="https://devchallenges.io" target="_blank">devChallenges.io</a>.
</div>

<div align="center">
  <h3>
    <a href="https://shigureyn.github.io/minimal-blog-card/">
      Demo
    </a>
    <span> | </span>
    <a href="https://github.com/shigureyn/minimal-blog-card">
      Solution
    </a>
    <span> | </span>
    <a href="https://devchallenges.io/challenge/minimal-blog-card">
      Challenge
    </a>
  </h3>
</div>

## Table of Contents

* [Overview](#overview)

  * [What I learned](#what-i-learned)
  * [Useful resources](#useful-resources)
* [Built with](#built-with)
* [Features](#features)
* [Acknowledgements](#acknowledgements)
* [Author](#author)

## Overview

![screenshot](./images/screenshot.jpg)

This is a responsive minimal blog card built as part of the devChallenges.io Minimal Blog Card challenge.

The goal of this project was to recreate the provided design as closely as possible using semantic HTML and CSS. The card includes an image, category tag, title, description, and author name.

This project helped me practice working with spacing, typography, colors, border radius, shadows, and responsive layout for a small UI component.

### What I learned

While building this project, I practiced:

* Creating a semantic HTML structure using `main`, `article`, `img`, `span`, `h1`, and `p`.
* Connecting and using a Google Font in a project.
* Working with design tokens such as colors, font sizes, spacing, and border radius.
* Centering a card on the page using CSS Grid.
* Creating a responsive card with `width: 100%` and `max-width`.
* Styling a tag/badge with `border-radius: 999px`.
* Using `object-fit` and `aspect-ratio` for responsive images.
* Improving visual hierarchy with typography, color, and spacing.

Example of the responsive card structure:

```css
.blog-card {
  width: 100%;
  max-width: 23rem;
  padding: 1rem;
  background-color: #ffffff;
  border-radius: 1rem;
  box-shadow: 8px 8px 20px 0px rgba(85, 85, 85, 0.08);
  overflow: hidden;
}
```

### Useful resources

* [Google Fonts - Sora](https://fonts.google.com/specimen/Sora) - Used for the project typography.
* [MDN - CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - Helped with centering the card.
* [MDN - object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) - Useful for controlling the card image.

### Built with

* Semantic HTML5 markup
* CSS custom properties
* CSS Grid
* Mobile-first workflow
* Google Fonts
* Responsive image styling

## Features

This project was created as a submission to the [Minimal Blog Card](https://devchallenges.io/challenge/minimal-blog-card) challenge from devChallenges.io.

Main features:

* Responsive blog card layout
* Minimal and clean UI
* Custom Google Font
* Category tag styling
* Rounded image and card corners
* Soft card shadow
* Semantic HTML structure

## Acknowledgements

Thanks to [devChallenges.io](https://devchallenges.io/) for providing this challenge and design reference.

## Author

* GitHub - [@shigureyn](https://github.com/shigureyn)
* Challenge - [devChallenges.io](https://devchallenges.io/challenge/minimal-blog-card)
