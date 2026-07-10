# Wireframe Wire-Line Layout

A fullscreen, edge-connected wireframe layout designed in light mode with local Manrope typography and fine gray borders.

## Project Structure
```text
Web Test/
├── .gitignore
├── 404.html
├── index.html
├── README.md
└── core/
    ├── fonts/
    │   ├── Manrope-Bold.ttf
    │   ├── Manrope-Medium.ttf
    │   ├── Manrope-Regular.ttf
    │   └── Manrope-Semibold.ttf
    ├── css/
    │   └── style.css
    └── js/
        └── app.js
```

## Practiced Concepts
- **Grid Layout**: Setting up a responsive dashboard shell with a fixed sidebar width and flexible right panel.
- **Flexbox Spacing**: Aligning top header options and shifting search inputs smoothly using flex distribution rules.
- **Custom Font Face rules**: Serving custom typography locally inside `core/fonts` to ensure correct rendering offline without external dependencies.
- **Interaction Scoping**: Linking active highlight triggers in `app.js` using CSS class toggle events.
