# Blaze

A single-page showcase website for **Blaze**, a college technical and non-technical event. It presents the event, its schedule and the competitions that visitors could join.

> Status: archived. The 2023 edition has ended, and the site is no longer deployed or maintained.

## Features

- Cover section, plus an event countdown timer
- About and quote sections
- Event listings split into **Technical** and **Non-technical** categories, each as a card with date, mode, rules and guidelines
- Contact section and footer
- Responsive layout built on Bootstrap

## Tech stack

| Area | Choice |
| :--- | :--- |
| UI | React |
| Build tool | Vite |
| Styling | Bootstrap (the minified CSS is bundled in `src/assets`) and custom CSS in `src/style.css` |

## Getting started

You need [Node.js](https://nodejs.org/) (or [nvm](https://github.com/nvm-sh/nvm) to manage versions).

```sh
git clone https://github.com/shree-rangaraju/Blaze.git
cd Blaze
npm install
npm run dev
```

Vite prints the local address to open.

| Command | What it does |
| :--- | :--- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

## Project structure

```
src/
  main.jsx, App.jsx           Entry point and page composition
  style.css                   Site styles
  Components/
    Navbar, Cover, Quote,
    About, Events, Contact,
    Footer                    Page sections
    EventCard, Technical,
    NonTechnical              Event cards and the two event groups
    CountDownTimer            Countdown to the event date
  assets/EventDetails/
    TechnicalDetails.jsx      Data for the technical events
    NonTechnicalDetails.jsx   Data for the non-technical events
```

## Customising for a new event

- **Events:** edit the arrays in `src/assets/EventDetails/TechnicalDetails.jsx` and `NonTechnicalDetails.jsx`. Each event has an `id`, `eventIdName`, `eventName`, `eventImage`, `eventDate`, `eventShortDetails`, `eventLongDetails`, `eventMode`, `rules`, `guidelines` and `submissionDetails`.
- **Countdown:** the target date is set in `src/Components/CountDownTimer.jsx`. It is currently a fixed date in 2023, so it needs updating.
- **Images:** event images are loaded from external URLs, so replace any that no longer resolve.

## Deployment

The project builds to static files, so any static host works. Run `npm run build` and publish `dist/`.
