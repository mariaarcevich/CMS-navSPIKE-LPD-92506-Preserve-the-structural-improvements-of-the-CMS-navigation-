# CMS Navigation — LPD-92506

> **Concept prototype, subject to change.** This is a design exploration, not a product commitment: features, names and flows may change or never ship. All data shown is fictitious.

**🔗 Option 1 — border line on scroll: [View live prototype](https://mariaarcevich.github.io/CMS-navSPIKE-LPD-92506-Preserve-the-structural-improvements-of-the-CMS-navigation-/)**

**🔗 Option 2 — elevation shadow on scroll: [View live prototype](https://mariaarcevich.github.io/CMS-navSPIKE-LPD-92506-Preserve-the-structural-improvements-of-the-CMS-navigation-/v2.html)**

---

Interactive prototype of the Liferay CMS app shell — sidebar navigation, top header, data tables, and the Details side panel — built with [Lexicon Vanilla](https://github.com/mariaarcevich) components.

## What does this prototype show?

- **Full sidebar navigation** — Home, Dashboard, Shared with me, Assets (All / Content / Files), Planning, Admin (Content Structures / Categorization) and Spaces all switch between real views inside the same page.
- **Header divider behavior** — the line under the top header is hidden by default and appears when the content area is scrolled, or when the Details panel is open.
- **Details side panel** — opens from the toolbar's info button and slides in/out from the right edge.
- **Header 88 - 80px-h** - Increase header height
- **Product name on top of the Product menu** - See CMS (Product name) on top of CMS Menu

## Option 1 vs Option 2

Both options share the same navigation, spaces drill-down and panel — the only difference is how the header signals that content is scrolled underneath it (or that the Details panel is open):

- **Option 1** (`index.html`) — a 1px border line appears under the header.
- **Option 2** (`v2.html`) — an elevation shadow (`--shadow-md`) appears under the header instead, so the scrolled content visually sits underneath it.

## Design reference

[Figma exploration file](https://www.figma.com/design/GYxgfX51jQhrzgChOIC37D/LPD-88120--EPIC--Improve-Liferay-Global-Navigation?node-id=2019-20602) — sections without a matching Figma frame were composed from existing Lexicon components as reasonable placeholders.

## How to navigate

Click any item in the left sidebar to switch views. Scroll the content area or click the ⓘ icon in a toolbar to see the header divider react.
