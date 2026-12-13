# Butter Story — Bakery & Cafe, Lucknow

A one-page website for Butter Story, a pure vegetarian bakery and cafe chain in Lucknow — handcrafted celebration cakes, pastries, macaroons, freshly brewed coffee and custom gifting.

Live: https://butter-story.vercel.app

## The Problem

A bakery and cafe chain needs a simple, beautiful online presence that shows what it bakes, where to find it and how to get in touch — without the cost and complexity of a full ordering system that a small business does not need yet.

## Why I Built It

I built this one-page website for Butter Story in October 2026 so the business has a clean, professional home on the web: its story, its menu highlights and its visit information in one place, in professional English.

## How It Works

The site is a single static page, `index.html`. It opens with a hero introducing Butter Story, then an about section, menu highlights (handcrafted celebration cakes, pastries, macaroons and freshly brewed coffee, plus custom gifting) and visit information for the Lucknow outlets. The design uses a warm cream, brown and gold palette with the Segoe UI font, and the page is fully responsive.

## Technologies Used

- HTML and CSS in a single page
- Vanilla JavaScript
- No build step and no backend
- Vercel for hosting

## Architecture

The repository holds exactly two files: `index.html`, the complete one-page website (hero, about, menu highlights and visit info), and this README. There is no build step, no server and no database: the file in the repository is exactly the file that is deployed.

## How to Run It

There is no build step. Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

To deploy, import the repository into Vercel.

## Limitations

- The site is informational only: there is no online ordering, table booking or delivery tracking.
- Menu and visit details are written into the page, so any change needs an edit to `index.html`.
- There is no content management system.

## What I'd Improve Next

- Add an online ordering or enquiry form for celebration cakes and custom gifting.
- Add a photo gallery of cakes and cafe interiors.
- Add opening hours and a map for each outlet.
- Add a way to update the menu without editing the HTML by hand.

## Engineering Decisions

- **A single static page over a framework or CMS:** a bakery website needs to load fast and be easy to maintain, so plain HTML/CSS/JS with no build step keeps hosting free and updates simple.
- **An informational site over an ordering system:** the business needed a web presence first, so the site focuses on story, menu and visit information rather than a shop that would need payment, stock and delivery handling.
- **One file over a multi-page site:** everything a visitor needs is on one page, so there is nothing to navigate and nothing to break.
