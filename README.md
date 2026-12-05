# TUAN & ASSOCIATES — Website

A minimalist, single-page organization portfolio. Plain HTML and CSS: no JavaScript, no build step, no external libraries.

## Files

```
Website\
├── index.html      The page (Introduction, About, Selected Projects, Our Team, Contact)
├── css\
│   └── style.css   The only stylesheet
├── assets\         Put logo.png here
└── README.md       This file
```

## Logo

Save the logo as:

```
Website\assets\logo.png
```

The name must be exactly `logo.png`, in lowercase. It appears in the header at a height of 40px.

Until the file exists, the header shows a small outlined box labelled "Logo".

To use a different format, such as SVG, change the `data` and `type` attributes of the `<object class="logo">` tag in `index.html`.

## Preview locally

Double-click `index.html` to open it in a browser. No server is needed.

## Replacing placeholders

All unfinished content is in square brackets, such as `[Project title]`, and is shown in grey.

To replace a placeholder:

1. Replace the bracketed text in `index.html` with the real content.
2. Remove `placeholder` from that element's `class` attribute so the text turns black or red as designed.

To add a project, copy one `<li class="project">…</li>` block and change the number.

## Brand rules

| Element | Rule |
|---|---|
| Font | Times New Roman everywhere, falling back to the browser's default serif |
| Background | White `#FFFFFF` |
| Red `#B00000` | Brand name, major section headings, subtle accents (link underline, project numbers, contact separators) |
| Black `#111111` | Body text, secondary headings, navigation |
| Dividers | 1px light grey hairline between sections only |
| Not allowed | Gradients, shadows, animations, decorative elements |

To change the brand red, edit `--red` at the top of `css/style.css`. It's the only place the red is set.
