# Claire's website

This site uses Jekyll and can be published by GitHub Pages from the repository's
publishing branch. In the repository settings, choose **Pages**, select
**Deploy from a branch**, and select the branch and `/ (root)` folder containing
these files. GitHub Pages builds the site when changes are pushed.

## Updating content

- Edit `_config.yml` for the name, subtitle, description, email, ORCID, profile
  image, and CV link. Put replacement images and the PDF in `resources/`.
- Edit `_includes/about.md` for the biography.
- Edit the Markdown files in `_projects/` for the research cards and pop-ups,
  including the publications list. Each file has settings between `---` lines:
  `card_title` is the card label, `title` is the pop-up heading, `image` is the
  card image, `image_alt` is its alternative text, and `order` controls the
  display order. Use a unique number for each entry.
- To add a research card, copy an existing project file, change its settings and
  text, and give it a unique `order`. Delete a project file to remove its card.
  Markdown supports paragraphs, `**bold**`, `*italic*`, and `[links](https://example.com)`.
- For an image within project text, use a base-path-aware URL, for example:
  `![Description]({{ '/resources/image.png' | relative_url }})`.

The HTML layout is in `_layouts/` and `index.html`; shared page elements are in
`_includes/`. The existing styling and JavaScript are in `css/` and `scripts/`.

## Preview locally

The GitHub Pages dependencies in `Gemfile.lock` work with Ruby 3.3. On macOS
with Homebrew, install it with `brew install ruby@3.3` if necessary, then run:

```sh
export PATH="$(brew --prefix ruby@3.3)/bin:$PATH"
export LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8
ruby --version
bundle install
bundle exec jekyll serve
```

The PATH change applies to the current terminal session; repeat it in a new
terminal before running Jekyll. Ruby 4 can resolve an older GitHub Pages
dependency set that fails with `undefined method 'tainted?'`.

Open the address printed by Jekyll, normally <http://127.0.0.1:4000/>.
Changes to `_config.yml` require restarting the server. For a project site
hosted under a subpath, set `baseurl` in `_config.yml` to that path (for example
`/repository-name`); leave it empty for this user site.
