# Luxury Mansy Store

A modern web storefront and product management app built with **React 18**, **Vite**, and **Firebase**, deployable directly to GitHub Pages.

---

## Features

- **Storefront UI**: Responsive navigation (`Navbar.jsx`), category filtering (`CategoryFilter.jsx`), and styled product cards (`ProductCard.jsx`).
- **Admin Panel (`AdminPanel.jsx`)**: Built-in interface for managing store products and catalog items.
- **Firebase Backend (`firebase.js`)**: Real-time cloud persistence powered by Firebase v10.
- **Fast Builds & Deployment**: Powered by Vite 5 with one-command `gh-pages` deployment.

---

## Project Structure

```text
mansy-store/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   ├── firebase.js
│   └── components/
│       ├── Navbar.jsx
│       ├── CategoryFilter.jsx
│       ├── ProductCard.jsx
│       └── AdminPanel.jsx
├── public/
├── index.html
├── vite.config.js
└── package.json
```

---

## Getting Started

```bash
npm install
npm run dev
```

### Production Build & Deploy
```bash
npm run build
npm run deploy
```

---

## License

MIT — Created by **Ahmed Elmansy** ([@AhmedELmansy1](https://github.com/AhmedELmansy1)).
