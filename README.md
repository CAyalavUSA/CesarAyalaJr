# Portfolio site

Built with Jekyll, hosted on GitHub Pages.

## File map (what to edit for what)

| Want to... | Edit this |
|---|---|
| Change your name, nav links, email/socials | `_config.yml` |
| Edit Home page text | `index.md` |
| Edit About/resume/contact text | `about.md` |
| Edit Security page content | `security.md` |
| Add a new project | Copy any file in `_projects/`, rename it, edit the text |
| Change colors/fonts/spacing | `assets/css/style.css` |
| Change the header/footer nav wrapper | `_includes/header.html` / `_includes/footer.html` |
| Change the overall page shell | `_layouts/default.html` (rarely needed) |

You should almost never need to touch `_layouts/` or `_includes/`
once things are working — day-to-day edits happen in the `.md` files.

## Local setup (macOS)

1. Install Ruby via [rbenv](https://github.com/rbenv/rbenv) (don't use
   the system Ruby that ships with macOS):
   ```
   brew install rbenv
   rbenv init
   rbenv install 3.3.0
   rbenv global 3.3.0
   ```
2. From this folder, install dependencies:
   ```
   bundle install
   ```
3. Run the local server:
   ```
   bundle exec jekyll serve
   ```
4. Open `http://localhost:4000` — it auto-rebuilds when you save a
   file (refresh the browser to see changes).

## Local setup (Windows)

1. Install Ruby via [RubyInstaller](https://rubyinstaller.org/) (pick
   the version with "WITH DEVKIT").
2. From this folder:
   ```
   bundle install
   bundle exec jekyll serve
   ```
3. Open `http://localhost:4000`.

## Publishing to GitHub Pages

1. Push this folder to a GitHub repo.
2. In the repo: **Settings → Pages → Source → Deploy from a branch**,
   pick `main` (or whichever branch you push to) and `/ (root)`.
3. GitHub builds and publishes automatically on every push — no
   separate build step needed. Your site will be live at
   `https://<username>.github.io/<repo-name>/`.

## Adding your resume

Drop a PDF into `assets/` (e.g. `assets/resume.pdf`) and make sure the
link in `about.md` matches the filename.

## Adding a new project

1. Copy one of the files in `_projects/` (e.g. `detection-engineering.md`).
2. Rename it, update the front matter (`title`, `status`, `tech`,
   `summary`, `order`), and write the content below the `---`.
3. It will automatically appear on `/projects/` — no other file needs
   to change.
