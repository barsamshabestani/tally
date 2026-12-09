# Contributing

Thanks for helping improve Tally!

1. Fork the repo and create a branch: `git checkout -b feature/my-idea`
2. Run locally: double-click `index.html` (no server needed; the offline cache only activates on https or localhost)
3. Keep it dependency-free: plain HTML, CSS and JavaScript
4. Test at desktop and phone widths, in light and dark mode
5. Update `CHANGELOG.md` and open a pull request

## Project structure

```
index.html           page markup
css/style.css        styles and theme tokens
js/app.js            app logic, storage, charts
js/register-sw.js    service worker registration
sw.js                offline cache
manifest.webmanifest PWA metadata
assets/icon.svg      app icon
```
