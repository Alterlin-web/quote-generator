# Quote Generator

A small browser app that shows a random quote and lets you share it on X. Built with plain HTML, CSS, and JavaScript — no build step or dependencies to install.

## Features

- Loads quotes from the [Jacinto Design quotes API](https://jacintodesign.github.io/quotes-api/data/quotes.json)
- Shows a random quote and its author (blank authors display as **Unknown**)
- Shrinks the type slightly for longer quotes
- **New Quote** picks another quote from the loaded list
- **X** opens a prefilled post in a new tab
- Shows a loading spinner while quotes are fetched
- Layout adjusts for screens under 1000px wide

## Run it

Open `index.html` in a browser. The page fetches quotes on load, so it needs an internet connection.

You can also serve the folder locally if you prefer:

```bash
npx serve .
```

Then open the URL printed in the terminal.

## Project structure

| File | Role |
| --- | --- |
| `index.html` | Page layout: quote, author, buttons, and loader |
| `style.css` | Layout, typography, button styles, and the loader animation |
| `script.js` | Fetches quotes, picks a random one, and handles the buttons |

## How it works

1. On load, `getQuotes()` fetches the JSON list and stores it in `apiQuotes`.
2. `newQuote()` chooses a random entry, fills `#quote` and `#author`, and toggles the `.long-quote` class when the text is longer than 50 characters.
3. The X button builds a `https://twitter.com/intent/tweet` URL from the current quote and author.
