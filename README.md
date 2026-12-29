<div align="center">

# 🌍 Country Flag CSS

**A lightweight CSS flag library by ZORVEX.**

Display country flags in your web projects with simple HTML classes — no JavaScript framework required.

[![Live Demo](https://img.shields.io/badge/Live-Flag%20Explorer-ff3548?style=for-the-badge&logo=googlechrome&logoColor=white)](https://zorvexbd.github.io/Country-Flag-CSS/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-171717?style=for-the-badge&logo=github)](https://github.com/zorvexbd/Country-Flag-CSS)
[![License](https://img.shields.io/badge/License-MIT-16a36a?style=for-the-badge)](LICENSE)

<br>

**BUILD. CREATE. INNOVATE.**

</div>

---

## ✨ Overview

Country Flag CSS is a simple, lightweight library for displaying country flags through CSS classes. Add the stylesheet to your project and use a country code class to show the flag you need.

Explore the available flags in the interactive **ZORVEX Flag Explorer**:

### [🚀 Open Country Flag Explorer](https://zorvexbd.github.io/Country-Flag-CSS/)

The explorer features:
- 🔎 Search countries by name or two-letter code.
- 🏳️ Browse flags in a responsive grid.
- 👁️ Preview a flag and its country code.
- 📋 Copy the ready-to-use HTML snippet.
- 📱 Responsive layout for desktop, tablet and mobile.

## 🚀 Quick Start

### Option 1 — Use jsDelivr CDN

Add the stylesheet inside your HTML `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/zorvexbd/Country-Flag-CSS@main/dist/css/flags.main.css">
```

### Option 2 — Download or clone

Clone the repository:

```bash
git clone https://github.com/zorvexbd/Country-Flag-CSS.git
```

Include the stylesheet using its local path:

```html
<link rel="stylesheet" href="dist/css/flags.main.css">
```

## 💻 Usage

Add an element with the `flag` class and the relevant lowercase country code:

```html
<!-- United States -->
<i class="flag flag-us" aria-label="United States"></i>

<!-- Bangladesh -->
<i class="flag flag-bd" aria-label="Bangladesh"></i>

<!-- Saudi Arabia -->
<i class="flag flag-sa" aria-label="Saudi Arabia"></i>

<!-- United Kingdom -->
<i class="flag flag-gb" aria-label="United Kingdom"></i>
```

### Complete HTML example

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Flag Project</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/zorvexbd/Country-Flag-CSS@main/dist/css/flags.main.css">
</head>
<body>
  <h1>My Country</h1>
  <p>
    <i class="flag flag-bd" aria-label="Bangladesh"></i>
    Bangladesh
  </p>
</body>
</html>
```

## 📐 Customize Flag Size

The flag size can be adjusted with the CSS `font-size` property:

```html
<i class="flag flag-us" style="font-size: 1rem;"></i>
<i class="flag flag-us" style="font-size: 2rem;"></i>
<i class="flag flag-us" style="font-size: 4rem;"></i>
```

You can also place flags beside text or other elements:

```html
<span><i class="flag flag-fr"></i> France</span>
<span><i class="flag flag-de"></i> Germany</span>
<span><i class="flag flag-jp"></i> Japan</span>
```

## 🌐 Available Flags

The library includes country, territory, dependency and special-region flags available in the repository.

Use the two-letter lowercase code in the class name:

| Country / Region | Code | CSS class |
|---|:---:|---|
| Bangladesh | `bd` | `flag-bd` |
| Saudi Arabia | `sa` | `flag-sa` |
| United States | `us` | `flag-us` |
| United Kingdom | `gb` | `flag-gb` |
| Canada | `ca` | `flag-ca` |
| Brazil | `br` | `flag-br` |
| France | `fr` | `flag-fr` |
| Germany | `de` | `flag-de` |
| India | `in` | `flag-in` |
| Japan | `jp` | `flag-jp` |
| Australia | `au` | `flag-au` |
| Ascension Island | `ac` | `flag-ac` |

For the complete available list, browse the [Flag Explorer](https://zorvexbd.github.io/Country-Flag-CSS/).

## 📦 CDN

**Latest main branch stylesheet:**

```text
https://cdn.jsdelivr.net/gh/zorvexbd/Country-Flag-CSS@main/dist/css/flags.main.css
```

You can use the same URL in your HTML `<link>` element. For production projects that need a fixed version, pin the CDN URL to a release tag or commit instead of tracking `@main`.

## 🌍 Browser Compatibility

The library is intended for modern browsers, including:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari
- Modern Android and iOS browsers

Rendering may depend on the CSS features used by the stylesheet and the browser version.

## 📁 Project Structure

```text
Country-Flag-CSS/
├── dist/
│   ├── css/
│   │   └── flags.main.css
│   └── flags/
│       ├── AC.svg
│       └── ...
├── src/
├── index.html
├── index.json
├── style.css
├── README.md
└── LICENSE
```

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Make your changes and test them.
4. Commit your changes.
5. Open a Pull Request.

For bugs or feature requests, please open an issue on GitHub.

## 📄 License

This project is distributed under the [MIT License](LICENSE).

## 🔗 Links

- **Live Flag Explorer:** https://zorvexbd.github.io/Country-Flag-CSS/
- **GitHub Repository:** https://github.com/zorvexbd/Country-Flag-CSS
- **CSS Stylesheet:** https://github.com/zorvexbd/Country-Flag-CSS/blob/main/dist/css/flags.main.css
- **jsDelivr CDN:** https://cdn.jsdelivr.net/gh/zorvexbd/Country-Flag-CSS@main/dist/css/flags.main.css

---

<div align="center">

**Made with ❤️ by [ZORVEX](https://github.com/zorvexbd)**

*BUILD. CREATE. INNOVATE.*

</div>
