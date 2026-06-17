# Scriptory

**A zero-dependency, standalone HTML format for publishing organized collections of resources** — links, local paths, copyable snippets, and informational notes — in a visually polished, touch-friendly interface.

No build step. No server. No frameworks. Just one `.html` file that works the moment you open it.

---

## What it is

At first glance, Scriptory is just an HTML document. But it's really a **format**: a self-contained way to package and present a curated list of resources — bookmarks, file paths, text snippets, anything you'd want organized in one place and accessible in two clicks.

Open the file, edit a single JavaScript object with your data, and you get a dark-themed, responsive panel with categorized lists, hover tooltips on desktop, tap-to-view modals on mobile, and one-click actions (open link / copy to clipboard) depending on what each item represents.

## Try it

Download `scriptory.html`, open it in your browser, and edit the `scriptory` object with your own categories and items.

Or build one visually with [Colibra Panels](https://www.colibra.cloud/utilities/ColPan/editor/): just enter your data and click "Exportar panel" (export panel) — no coding required.

## Features

- **Single file, no dependencies** — works offline, no installation, no build tools.
- **Four item types**, inferred automatically from the data: remote links (`http://` or `https://`), local paths (copied to clipboard), copyable text notes, and informational notes (description only, nothing to copy).
- **Responsive grid** — configurable column count on desktop, adapts down to a single column on mobile.
- **Tooltips on desktop, modals on mobile** — descriptions appear on hover or on tap, with basic HTML support (`<br>`, `<b>`, `<i>`, `<a>`).
- **Customizable header (upbar)** — optional logo, document name, and credits, with full control over SEO metadata (`<title>`, description, Open Graph, favicon).
- **Color-coded categories** — each category gets an automatically assigned color scheme, cycling through item colors for visual variety.
- **Skeleton placeholders** — empty items can be used to keep equal-height lists across columns.

## Data structure

All content lives in a single JavaScript object called `scriptory`:

```js
var scriptory = {

  name: "My Scriptory",

  config: {
    columns: 5   // number of columns on desktop (optional, defaults to 5)
    // ...additional optional settings: title, description, logoUrl,
    // generator, linkTarget, and more — all documented inline in the file.
  },

  data: [
    { modName: "Quick links",
      modBars: [
        { ttl: "GitHub",
          lnk: "https://github.com/",
          dsc: "Code hosting platform." },
        { ttl: "Project folder",
          lnk: "/Users/me/Projects",
          dsc: "Local path, copied to clipboard on click." },
        { ttl: "Email signature",
          lnk: "() Best regards,",
          dsc: "Copyable text snippet." },
        { ttl: "Heads up",
          lnk: "()",
          dsc: "Informational note — nothing to copy, just this description." }
      ]
    }
  ]

};
```

Each item's behavior is inferred from its `lnk` field:

| `lnk` value | Behavior |
|---|---|
| `"https://..."` or `"http://..."` | Opens the link (new tab by default) |
| `"/some/path"` (anything not starting with `http` or `()`) | Copies the path to the clipboard |
| `"() some text"` | Copies `some text` to the clipboard |
| `"()"` | No copyable text — just an informational note shown in the description |

The full set of options — SEO metadata, header customization, link targets, generator credits, and more — is documented with inline comments directly inside `scriptory.html`, right above the `scriptory` object.

## About Colibra Panels

Scriptory is also the export format used by [Colibra Panels](https://www.colibra.cloud/utilities/ColPan/editor/), a web app for collecting and organizing resources visually. It lets people with little or no development experience build their own Scriptory panels without writing any code.

## License

BSD 2-Clause. See [LICENSE](LICENSE) for details.
