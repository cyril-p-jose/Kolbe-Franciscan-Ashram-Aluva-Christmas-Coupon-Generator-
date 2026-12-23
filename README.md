# Christmas Coupon A4 Print Generator — Kolbe Franciscan Ashram, Aluva

A zero-backend, single-page web application for generating and printing sequentially numbered A4 Christmas coupons with customizable grid layouts, orientation, borders, and original crib artwork.

## Live Demo

- **Web App:** [Open Live Generator](https://kolbe-franciscan-ashram-aluva-christmas-coupon-generator.cyrilpj.workers.dev/)

## Preview

![Christmas Coupon A4 Print Generator Preview](./preview.png)

## Features

- **Custom Serial Numbering:** Set starting and ending numbers (up to 2,000 coupons per batch) with Plain (`1, 2, 3`), 3-Digit (`001, 002`), or 4-Digit (`0001, 0002`) formatting.
- **Flexible A4 Grid:** Configure **1–12 rows × 1–6 columns** per A4 sheet with live range, coupon, and sheet counters.
- **Orientation Support:** Switch seamlessly between **Portrait (210×297 mm)** and **Landscape (297×210 mm)** layouts.
- **Cut Guides:** Choose between **Dashed Cut-Lines** or **Solid Thin Lines** with clean `6mm` spacing between coupons.
- **Adaptive Typography:** Automatically scales parish header, title, coupon number, and greeting font sizes based on cell dimensions.
- **Print-Ready Output:** Built with `@media print` styling for crisp black-and-white text and full-quality crib artwork (`./crib-sketch.png`).

## Tech Stack

- **HTML5 & Vanilla JavaScript**
- **Tailwind CSS** (CDN)
- **Google Fonts** (`Cinzel`, `Cormorant Garamond`, `Inter`)
- **Cloudflare Workers / Pages** (Hosting)

## Project Structure

```text
├── index.html          # Main application, styles, and print logic
├── crib-sketch.png     # Crib artwork displayed on each coupon
├── preview.png         # Screenshot for README preview
└── README.md           # Project documentation
