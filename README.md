# Somebody Find Diego

Source for [dgoscn.com](https://dgoscn.com/), a single page Hugo site.

## Updating the content

All resume content lives in `data/resume.toml`. Add a new `[[work]]` block at the top when you change jobs and update the `when` text of the previous one. Jobs show in the order they appear in the file.

Name, intro text, email and social links live in `config.toml`.

## Running locally

```sh
hugo server
```

Hugo 0.172.4 standard edition is enough. There is no Node, Tailwind or theme dependency.

## Deploying

Every push to `main` runs `.github/workflows/gh-pages.yml`, which builds the site and publishes it to GitHub Pages.

## Credits

Fonts are Bricolage Grotesque and IBM Plex Sans, both under the SIL Open Font License. The license texts sit next to the font files in `static/fonts`.
