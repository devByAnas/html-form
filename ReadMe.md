# Registration Form

A clean, styled HTML/CSS registration form with a warm editorial aesthetic.

## Overview

A single-page registration form built with vanilla HTML and CSS. Features a card-based layout with three fieldset sections, custom-styled inputs, and a warm neutral color palette with terracotta accents.

## Structure

```
├── index.html
└── style.css
```

## Features

- **Three-section form layout** — Personal Information, Contact Details, and Account Setup
- **Responsive two-column grid** for paired fields (first/last name, passwords)
- **Custom-styled controls** — radio buttons, checkboxes, and a select dropdown all match the design system
- **Focus states** with accent-colored outlines and subtle shadows
- **Google Fonts** — DM Serif Display (headings) and DM Sans (body)
- Subtle radial gradient background with card shadow

## Form Fields

| Section | Fields |
|---|---|
| Personal Information | First Name, Last Name, Date of Birth, Gender |
| Contact Details | Email, Phone, Street Address |
| Account Setup | Username, Password, Confirm Password, Account Type, Interests |

## Design Tokens

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#f4f0e8` | Page background |
| `--card` | `#fffdf9` | Form card background |
| `--accent` | `#c8501a` | Buttons, focus rings, links |
| `--ink` | `#1a1714` | Primary text |
| `--ink-light` | `#6b6460` | Secondary/muted text |
| `--border` | `#ddd8d0` | Input and fieldset borders |


## Customization

- **Colors** — Edit the CSS custom properties in the `:root` block inside `style.css`
- **Fonts** — Swap the Google Fonts `<link>` in the `<head>` and update `--font-head` / `--font-body`
- **Fields** — Add or remove `<div class="form-group">` blocks inside any `<fieldset>`
- **Account types** — Edit the `<option>` elements inside the `#role` select

---

## 👨‍💻 Author
> devByAnas
