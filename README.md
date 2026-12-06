# Ahmed Sameh Sobhy - portfolio (dark)

Live: https://ahmedsamehsobhy.vercel.app

Static portfolio for Ahmed Sameh Sobhy, senior network security engineer in Cairo.
The whole site is one file: `index.html` carries its own CSS and JavaScript inline,
so there is no build step and no framework. The only outside request the page makes
is Google Fonts (Inter and JetBrains Mono).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The site: markup, styles and script |
| `avatar.jpg`, `portrait.jpg` | Photos used on the page |
| `portrait-src.jpg` | Original, higher resolution portrait the two above were cut from |
| `Ahmed-Sameh-Sobhy-CV.pdf` | The CV served by the download button |

## Deploying

Hosted on Vercel as a static site: the folder goes up as-is, no build command,
no output directory. To view it locally, open `index.html` in a browser.

## Editing

Content lives in the markup of `index.html`; colours and type scale are CSS custom
properties in the `:root` block at the top of the `<style>` element.
