# The Daily Scroll

The newsstand: every edition world in one place, each with its own home, and the workshop behind the Admin key at the foot of the page.

- `index.html` is the whole site.
- `scripture.json` holds Scripture overrides. Every card starts in the ESV; an entry here replaces its reference, translation or text, for example:
  `{"kings": {"tr": "NKJV", "text": "..."}}`
- Netlify publishes this folder as it is. There is no build step.
