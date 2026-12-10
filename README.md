# Manga Shelf

**COSC 219 Final Project by Jen Juanich & Reyan Ragual**

**Live site:** [https://optimusjaeyy.github.io/COSC219_Final_Project/]

**Repository:** [https://github.com/optimusjaeyy/COSC219_Final_Project]

---

## What it does

Manga Shelf is a client-side website for browsing and searching manga, manhwa, and manhua using live data from
AniList API. Users can filter by type (country of origin), status and genre, open a series for its details, and save it to a shelf. Shelves, ratings and comments are stored in the browser with `localStorage`, so they are still there on the next visit.

## Who it is for

Manga, manhwa, and manhua readers who want to keep track of what they are reading, plan to read, or have finished, and leave themselves a comment and rating.

## Features

- **Browse and search** with title suggestions as you type (debounced, so it does not send a request for every keystroke)
- **Filters** for type (manga / manhwa / manhua), status and genre, with a Reset button
- **ONLY Safe For Work** titles are shown as NSFW works are blocked using
  `isAdult = false` in the fetch query written in _api.js_
- **Load More** pagination
- **Series detail page** with cover, score, original language, author, status, chapters, genres and description
- **Shelves** ("Plan to Read", "Reading", "Completed", "Dropped"), chosen on the detail page and listed on the My Shelves page, with a badge on browse cards for saved series
- **Rating (1 to 5) and comment** for each series, saved locally
- **Loading, empty, loaded and error states** on the browse, detail and shelf pages
- **Dynamic Website Layout** for both phone, laptop, and other devices

## API used

**[AniList GraphQL API](https://docs.anilist.co)** at `https://graphql.anilist.co`

- Free, and no API key is needed, so **there are no secrets anywhere in this repository**.
- It allows requests from the browser (CORS), which we tested before the proposal.
- Rate limit: about 90 requests per minute. The search suggestions are debounced to stay well under it.
- Manga, manhwa and manhua are all `type: MANGA` in AniList. They are told apart by `countryOfOrigin` (`JP`, `KR`, `CN`).

## Project structure

```
index.html        Browse page
detail.html       Series detail, shelf choice, rating and comment
shelf.html        My Shelves
css/
  styles.css
js/
  api.js          AniList requests (one shared request() helper)
  utils.js        Small helpers shared by several pages
  storage.js      localStorage for shelves and reviews, with corrupt-data handling
  main.js         Browse page
  detail.js       Detail page
  shelf.js        My Shelves page
img/              Icons
```

# Manga Shelf

## COSC 219 Final Project by Jen Juanich & Reyan Ragual

---

## AI Use Declaration

We used Claude AI during the project for:

- **Planning:** idea generation, comparing options and refining the proposal
- **Starter code:** a starter version of `js/api.js` (the AniList fetch wrapper) and skeletons with `TODO` comments for other files, which we then wrote, edited and tested ourselves
- **Explanations:** how `fetch`, `async/await`, GraphQL, `localStorage` and event delegation work
- **Debugging:** reading our error messages and code and pointing out bugs, such as selector typos, a missing `?id=` in links, and merge-conflict leftovers
- **Review:** checking our code against the project rubric, and drafting checklists and demo outlines

We tested the code ourselves (including first-visit, corrupt-data, offline and keyboard-only tests) and can explain every part of it.

## Division of work

We split the work by feature, so each of us builds our part end to end
(HTML, CSS, and JavaScript) and can explain it at the demo.

**Jen Juanich**

- Search Box, and filters (origin, genre, status)
- Results grid with "Load More" Pagination
- Loading, empty, loaded and error states for the result
- Shelves("Plan to Read", "Reading","Completed") and personal ratings
- Saving to localStorage, with handling for missing or corrupt data

**Reyan Ragual**

- Responsive layout of the page

**Shared work (written together)**

- The fetch wrapper that talks to the AniList API
- The series detail view
- Keyboard and accessibilty testing
- Deployment to GitHub Pages and final README

We reviewed each other's commits and pull requests so both of us can explain all of the code.

### Live site: [https://optimusjaeyy.github.io/COSC219_Final_Project/]

### Repository: [https://github.com/optimusjaeyy/COSC219_Final_Project]
