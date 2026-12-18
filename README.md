# NoKey040Hub

A fast, static gaming guide site built with plain HTML, CSS and vanilla JavaScript. All paths are relative so it works from a GitHub Pages project subfolder.

## Add a post in five steps
1. Open `posts.json` and add an object, newest dates first; use a unique lowercase `id`.
2. Add `images/<id>.jpg` (an original or openly licensed cover) and set its path in `cover`.
3. Add a title, game, date, description, four `{ "title", "text" }` steps and read time.
4. Set your real `script`, `mediafire` and `mega` URLs; alternatively use the private `tool.html` post builder to prepare JSON.
5. Validate the JSON, preview `index.html` and `post.html?id=<id>`, then publish the files.

## Add a language in five steps
1. Copy `lang/en.json` to a new locale filename such as `lang/de.json`.
2. Translate each interface string while keeping the JSON keys unchanged.
3. Add the locale code, display name and flag to the language `<select>` on each page.
4. Add optional `translations[locale]` objects to posts for translated `title`, `description` and `steps`; English is the fallback.
5. Test switching languages and check `<html lang>`, page title and localStorage behavior.

The site name, festive-animation flag, palette and contact email are in `config.js`; theme variables are in `style.css`. Set `festive` to `false` to disable holiday decoration (when enabled in the seasonal styling). No external dependencies or build step are required.
