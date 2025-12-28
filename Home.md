# VyomaCSS Wiki

Welcome to the **VyomaCSS Wiki** 🎉
This wiki is the official documentation space for **VyomaCSS**, a lightweight, SCSS-based CSS framework built under **Vyoma Labs** for indie developers and beginners.

---

## 🌱 What is VyomaCSS?

VyomaCSS is a **modern, minimal CSS framework** written in **SCSS**. It focuses on:

* Simplicity over complexity
* Readable, hackable source code
* Utility-first helpers + clean components
* Learning-friendly architecture

VyomaCSS is not trying to replace Bootstrap or Tailwind. It is built to **teach**, **experiment**, and **grow with the developer**.

---

## 🚀 Getting Started

VyomaCSS can be used via **CDN**, **npm**, or directly in **SCSS projects**.

### Installation (via npm)

```bash
npm install vyomacss
```

### Using in HTML

#### Option 1: CDN (Quick Start)

```html
<link rel="stylesheet" href="https://psjdeveloper.github.io/vyomacss/dist/vyoma.css">
```

#### Option 2: Local (node_modules)

```html
<link rel="stylesheet" href="node_modules/vyomacss/dist/vyoma.css">
```

```html
<link rel="stylesheet" href="node_modules/vyomacss/dist/vyoma.css">
```

### Using with SCSS

```scss
@use "vyomacss";
```

---

## 🧱 Project Structure

VyomaCSS follows a clean **SCSS architecture** inspired by real-world design systems.

```text
scss/
├── abstracts/
│   ├── _variables.scss
│   ├── _mixins.scss
│   └── _functions.scss
├── base/
│   ├── _reset.scss
│   └── _typography.scss
├── utilities/
│   ├── _spacing.scss
│   ├── _text.scss
│   └── _display.scss
├── components/
│   ├── _button.scss
│   └── _card.scss
├── main.scss
```

---

## 🎨 Design Tokens (Variables)

All core design values live in `_variables.scss`.

### Colors

```scss
$primary: #4f46e5;
$danger: #ef4444;
$dark: #111827;
$light: #f9fafb;
```

### Spacing Scale

```scss
$spaces: (
  0: 0,
  1: 0.25rem,
  2: 0.5rem,
  3: 1rem,
  4: 1.5rem,
  5: 3rem
);
```

---

## 🧩 Utilities

Utilities are small, reusable classes for rapid UI building.

### Spacing Utilities

```html
<div class="p-3 m-2">Content</div>
```

### Text Utilities

```html
<p class="text-center text-primary">Hello Vyoma</p>
```

Available utilities include:

* Margin / Padding
* Text alignment
* Text colors
* Display helpers

---

## 🧱 Components

### Buttons

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-danger">Danger</button>
```

### Cards

```html
<div class="card">
  <h3>Card Title</h3>
  <p>Simple card component</p>
</div>
```

---

## 🛠 Mixins

Mixins help keep components consistent.

Example: Button base mixin

```scss
@mixin button-base {
  padding: 0.5rem 1rem;
  border-radius: $radius-md;
  border: none;
  cursor: pointer;
}
```

---

## 🎯 Customization

VyomaCSS is meant to be customized.

You can:

* Override variables before importing
* Add your own utilities
* Remove components you don’t need

Example:

```scss
$primary: #22c55e;
@use "vyomacss";
```

---

## 🤝 Contributing

VyomaCSS is **open-source and community-driven**.

Ways to contribute:

* Improve documentation
* Add utilities or components
* Fix bugs
* Suggest ideas

Steps:

1. Fork the repository
2. Create a new branch
3. Make changes
4. Open a Pull Request

---

## 🗺 Roadmap

* [ ] Grid system
* [ ] More components
* [ ] Dark mode
* [ ] Documentation site
* [ ] Plugin system

---

## ❤️ Philosophy

> VyomaCSS is not about being the biggest framework.
> It is about being **understandable**, **approachable**, and **yours**.

Built with curiosity by **Prasoon Jadon** under **Vyoma Labs**.

---

## 🔗 Links

* GitHub Repository
* npm Package
* Dev.to Launch Post

(Links can be added here)
