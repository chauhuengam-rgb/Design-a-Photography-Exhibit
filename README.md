# Photography Exhibit

A responsive-ready gallery page for a photography exhibit built with HTML and [Tailwind CSS](https://tailwindcss.com/) (via CDN), displaying framed photo cards with titles and descriptions on a dark background.

## Features

- Three-column CSS Grid layout (`.main-container` using `grid`, `grid-cols-3`, and `gap-6`) centered inside a `max-w-6xl` container.
- Exhibit cards (`.card`) with rounded borders (`rounded-xl`), dark surface styling (`bg-stone-900`), and padding (`p-4` on the first two cards and `p-6` on the third card).
- Cropped, uniform-height photographs (`w-full`, `h-52`, `object-cover`, `rounded-lg`) with descriptive `alt` text.
- Typography hierarchy for each exhibit item using `.subheading` (`font-semibold`, `text-xl`) and `.description` (`text-sm`, `text-stone-300`).

## Tech Stack

- **HTML5**
- **Tailwind CSS** (CDN)

## How to Run

1. Save the markup as `index.html`.
2. Open `index.html` directly in a web browser or serve it using a local development server (such as VS Code Live Server).

## Project Structure

- `index.html` — Complete page structure, Tailwind CDN setup, grid layout, and exhibit cards.