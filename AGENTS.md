# Repository Guidelines

## Project Structure & Module Organization

This repository is a single static HTML prototype. The primary file is `index.html`, which contains the page markup, embedded CSS, and a small scroll animation script. There are no separate source, build, or test directories yet.

Keep future assets next to `index.html` unless the project grows enough to justify subdirectories. Suggested layout if assets are added:

- `assets/img/` for product, restaurant, and historical images referenced by the TODO placeholders.
- `assets/fonts/` for local font files such as Ponomar Unicode.
- `assets/css/` and `assets/js/` only if embedded styles or scripts become hard to maintain.

## Build, Test, and Development Commands

No package manager or build step is configured. Use a static server for local preview:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

For a quick file-only preview, opening `index.html` directly in a browser is also acceptable, but a local server better matches deployed static hosting behavior.

## Coding Style & Naming Conventions

Use 4-space indentation, matching the existing HTML, CSS, and JavaScript. Keep semantic slide comments like `<!-- Слайд 4: ... -->` when adding or moving sections. Prefer clear class names in kebab case for CSS (`gold-frame`, `two-columns`) and descriptive asset names that match the existing TODO references, for example `IMG_1005.png` or `crest.png`.

The page content is Russian-first with selected English brand phrases. Preserve that tone and avoid replacing intentional brand terms such as `GOLDEN LION CHOCOLATE`.

## Testing Guidelines

There is no automated test suite. Before submitting changes, manually verify:

- The page loads with no browser console errors.
- Layout works at desktop width and mobile width around `375px`.
- New images render, have stable sizing, and do not distort key content.
- Buttons and links either point to valid destinations or remain intentional placeholders.

## Commit & Pull Request Guidelines

This workspace has no available Git history, so follow simple imperative commit messages such as `Add product image assets` or `Refine mobile layout`.

Pull requests should include a short summary, screenshots or screen recordings for visual changes, a list of manually tested viewport sizes, and notes for any remaining TODO placeholders.

## Security & Configuration Tips

Do not add credentials, private links, or unpublished contact details to `index.html`; visitors can read static source. Keep sensitive configuration outside this repository.
