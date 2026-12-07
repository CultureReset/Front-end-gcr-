# Front-end-gcr-

**What it is:** an early public front end for Gulf Coast Radar (GCR), from July 2026. It is plain HTML, CSS and JavaScript, about 20 KB in total.
**What it does:** shows a searchable, paged grid of businesses. A business page shows details, hours, photos and content sections, and opens each "installed tool" (booking, song requests) as a pop-up form. Everything comes from a separate REST API, by default `http://localhost:3001`.
**Status:** abandoned prototype. There are two code commits, both on 2026-07-30. The README describes it as the front half of `Api-layer-` and says both were later replaced by `gcr-unified` and `gcr-api-clean`.

## Where it fits

This is a prototype of the **Gulf Coast Radar** public visitor guide in A NEXT GENT. It talks only to the `Api-layer-` Express server, which runs on port 3001 (`PORT` default in that repo's `server.js`) and serves `/api/entities`, bookings, song requests and tools. It has no connection to the box, Paperclip or approvals.

## How it works

1. `index.html` sets `window.GCR_API_BASE` (default `http://localhost:3001`) and loads `js/api.js` and `js/entities-list.js`.
2. `js/api.js` defines the `Api` client:
   - `listEntities(params)` → `GET /api/entities?page&limit&search&type`
   - `getEntity(slug)` → `GET /api/entities/:slug`
   - `submitBooking(slug, payload)` → `POST /api/entities/:slug/bookings`
   - `submitSongRequest(slug, payload)` → `POST /api/entities/:slug/song-requests`
3. `js/entities-list.js` renders a grid of 24 cards per page, with a 300 ms debounced search, a type filter (business/topic) and Prev/Next paging. Each card links to `entity.html?slug=…`.
4. `entity.html` + `js/entity-detail.js` fetch `{entity, tags, tools, hours, photos, sections}` and render a hero image, the header, tags, tool buttons, an hours table, a photo strip, and sections by `section_type` (`rich_text`, `bullets`, `items`, `groups`, `cards`, `photos`, `location`, `hours`).
5. `js/tools.js` maps `tool_key` to a pop-up renderer:
   - `booking`: name, email, phone, party size, date, time and notes, posted to bookings.
   - `song_requests`: name, song, tip amount, and tip method (Cash App/Venmo), posted to song requests.
   - Any other tool shows "This tool isn't wired up yet."

## What's inside

| Path | What it contains |
|---|---|
| `index.html` | Business list page |
| `entity.html` | Single business page |
| `js/api.js` | Fetch wrapper and `Api` client |
| `js/entities-list.js` | List page logic: search, filter, paging |
| `js/entity-detail.js` | Business page rendering |
| `js/tools.js` | Pop-up modal and the booking and song-request tools |
| `css/styles.css` | Styles with light and dark themes using CSS variables |
| `.gitignore` | Ignores `.DS_Store` and `node_modules/` |

## Run / deploy

1. Start the `Api-layer-` server (port 3001).
2. Serve this folder with any static server, for example `python3 -m http.server 8080`, and open `index.html`.

To use a different API, set `window.GCR_API_BASE` in the inline script at the top of `index.html` and `entity.html`. There is no build step, no env vars and no deploy config.

## Last month

- 2026-11-11: two README commits. The first one accidentally created a file named `{"message":"Not` (an API error body used as the file name), and the second renamed it to `README.md`. There were no code changes.

## Gaps and risks

- API data goes into `innerHTML` without escaping (names, descriptions, tags, captions), so the pages are open to XSS if the API data is untrusted.
- Only the booking and song-request tools are implemented.
- The API base is hard-coded to localhost in two HTML files.
- The README says it was superseded by `gcr-unified` / `gcr-api-clean`.
- No secrets found.
