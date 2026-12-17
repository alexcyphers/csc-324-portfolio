# Development Portfolio

A portfolio site built with [Jekyll](https://jekyllrb.com/) and the
[Just the Docs](https://just-the-docs.com/) theme. GitHub Pages builds it
automatically from the Markdown files, so you don't need to install anything.

## Put it on GitHub

1. Create a new **public** repository on GitHub named `portfolio`.
   (If you choose a different name, change `baseurl` in `_config.yml` to match.)
2. Upload everything in this folder to the repository: on the repo page, click
   **Add file → Upload files** and drag in the folder contents (or use `git`).
3. In the repo, go to **Settings → Pages**. Under *Build and deployment*, set
   **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**.
4. After a minute or two, the site will be live at
   `https://YOUR-USERNAME.github.io/portfolio/`.
5. In `_config.yml`, replace `YOUR-USERNAME`, `YOUR-ORG`, and `YOUR-PROJECT`.

## Editing

| What | Where |
|:-----|:------|
| Site title, links, theme color | `_config.yml` |
| Home page | `index.md` |
| Competency pages | `development/`, `verification/`, `design/`, `engineering/` |
| Screenshots and images | `assets/images/` |

Each competency page has yellow **To do** boxes where your answers go. Replace
each box with your own writing, and delete the `{: .todo }` line above it.

The advanced competencies are labeled **Advanced**. Delete the pages you are not
completing, and remove their rows from the table in `index.md`.

You can edit any file directly on GitHub (pencil icon). The site rebuilds
each time you save.

## Preview locally (optional)

This needs Ruby. Run:

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000/portfolio/.
