# BIC21203 Web Development – Lab 4b: Client-Side Scripting (JSON and jQuery)

- **Name / Student ID:** Musab AliMohamed Musa / BI240029
- **Session:** 2026/2027

## Files
| File | Question | Description |
|---|---|---|
| `books.json` | Q1 | Valid JSON with a top-level `"books"` array of two book objects (`title`, `author`, `publicationYear`, `genres`). |
| `books.html` | Q2 | Uses `fetch()` to read `books.json` and displays (a) title of the first book, (b) author of the second book, (c) genres of both books grouped by title. Shows a friendly error message if the request fails or the JSON is invalid. |
| `jquery-dom.html` | Q3 | Loads jQuery 4.0.0 (full build, official CDN) and implements `.text()`, `.addClass()` and `.on("click", ...)` as the jQuery equivalents of the three native operations. |
| `screenshots/` | – | Screenshots of the outputs. |

## How to run
`books.html` must be served over HTTP (do **not** open it with `file://`, otherwise `fetch()` is blocked).

1. Open this folder in VS Code and start **Live Server** (Open with Live Server on `books.html`),
   or run `python3 -m http.server 5500` in this folder and open `http://localhost:5500/books.html`.
2. Open `http://localhost:5500/jquery-dom.html` for Q3 (needs Internet access for the jQuery CDN).

## Screenshots
![books.json](screenshots/q1-books-json.png)
![books.html](screenshots/q2-books-html.png)
![jquery-dom before](screenshots/q3-before.png)
![jquery-dom after](screenshots/q3-after-load.png)
![jquery-dom click](screenshots/q3-after-click.png)
