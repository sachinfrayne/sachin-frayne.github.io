# sachinfrayne.com

A static site served by GitHub Pages. The custom domain `sachinfrayne.com` is forwarded from GoDaddy to this repo, so pushing to `main` publishes the site. No server runs anywhere.

Site copy lives in `site.json` (name, intro, about paragraphs, topics, and links). HTML templates live in `templates/`, and styles live in `styles.css`. The Qdrant post's series plan is in `series.md`.

## Rules for blogs

- **Every post links back to the home page.** Keep the site header at the top of the page, copied from `templates/post.html`. It links to `../index.html`.
- **Every benchmark post includes a Pareto chart.** Plot recall against throughput, with the Pareto frontier (each variant's best trade-offs) as the bold line, and put it somewhere in the post with alt text. Build it from the benchmark's comparison CSV so the chart matches the data.
- **Images are optional, but any image needs alt text.** A hero image is recommended. If you add one, give the post's `blogs.json` entry `image` and `imageAlt`.
- **Review drafts locally before committing.** Open `index.html` in a browser and read the post there. Commit and push only after the owner has approved it.
- **`drafts/` is git-ignored.** Use it for private notes, research, and idea lists. Nothing in it is part of the site.

## Adding a blog

1. Copy `templates/post.html` to `blogs/your-slug.html` and write the post. Update the `<title>`, the `description`, and the `og:` tags (`og:title`, `og:description`, `og:url`, `og:image`) to match the post.
2. Optionally add a hero image at `images/your-slug.jpg` (full size, JPEG), show it at the top of the post, and write its alt text.
3. Add an entry to `blogs.json` with `title`, `date` (YYYY-MM-DD), `url` (`blogs/your-slug.html`), and `excerpt`. If the post has a hero image, also add `image` (`images/tiny/your-slug.jpg`) and `imageAlt`.
4. Set up the build once. macOS system Python does not allow `pip install` outside a virtual environment, so create one in the repo:

```bash
python3 -m venv .venv
.venv/bin/pip install Pillow
```

5. Regenerate the index and thumbnails:

```bash
.venv/bin/python scripts/build_index.py
```

The build creates `images/tiny/` thumbnails at 30% scale and writes `index.html`, with 10 posts per page, newest first. Extra pages are written as `page-N.html`. The build runs on your machine, and the output files are committed, so the site stays static.

6. Open `index.html` in your browser and check the post, its image, and the home link.
7. After approval, commit the post, its image and thumbnail, `blogs.json`, and the regenerated `index.html`, then push to `main`.

## Tests

`scripts/check_blog_snippets.py` runs the Qdrant post's code blocks against a Qdrant server:

```bash
QDRANT_URL=http://localhost:6333 python scripts/check_blog_snippets.py
```

It needs a running Qdrant server (for example, `docker run -p 6333:6333 qdrant/qdrant`). It uses only the Python standard library.
