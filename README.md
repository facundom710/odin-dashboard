# Admin Dashboard

A simple frontend admin dashboard built as part of **The Odin Project** curriculum. The main goal of this project is to practice combining **CSS Grid** and **Flexbox** to build a clean, responsive layout without JavaScript.

## Overview

The dashboard simulates an inventory management interface with a minimal dark theme:

- **Header**: Search bar, notification and message icon buttons, and a mobile menu toggle.
- **Sidebar**: Primary and secondary navigation links plus a user account footer. On screens `≤ 900px`, it turns into a CSS-only slide-over drawer.
- **Main Content**:
  - **Low Stock Products**: Product cards highlighting low, critical, and out-of-stock items.
  - **Daily Metrics**: Summary panel with key daily figures.
  - **Recent Orders**: Responsive data table tracking order statuses (`Pending`, `Shipped`, `Delivered`).
  - **Recent Activity**: Chronological list of recent store events.

## Built With

- **HTML5**: Semantic elements, tables, and inline SVGs.
- **CSS3**: CSS Grid, Flexbox, custom properties, advanced selectors, positioning, CSS functions (`minmax()`, `repeat()`, `min()`), and media queries.

## Concepts Practiced

- **CSS Grid & Flexbox together**: Grid for the page shell (`aside`, `header`, `main`), main content areas, and product card grid; Flexbox for navigation groups, header controls, cards, and metric rows.
- **Intermediate HTML**: Inline SVGs (`fill: currentColor`) and structured data tables.
- **Intermediate CSS**:
  - Base reset and `box-sizing: border-box`
  - Custom properties (`:root`) for theme tokens
  - Advanced selectors (`~`, `:checked`, `:focus-visible`, `:last-child`) for the CSS-only mobile drawer
  - Fixed positioning and `z-index` layering for the drawer and backdrop
  - Responsive layout with `minmax()`, `min()`, and media queries

## Project Structure

```text
odin-dashboard/
├── index.html
├── style.css
├── README.md
└── assets/
    └── icons/
        └── menu.svg
```

## Credits

All icons used in this project (both inline SVGs and files in `assets/icons/`) come from [Material Design Icons](https://pictogrammers.com/library/mdi/) and are used under the terms of the [Pictogrammers license](https://pictogrammers.com/docs/general/license/).
