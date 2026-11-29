# Vikhil Sonna — academic website

Built with [AcademicPages](https://github.com/academicpages/academicpages.github.io) (Jekyll) and deployed to GitHub Pages by the workflow in `.github/workflows/jekyll.yml`.

## Where to edit

| What | File |
|---|---|
| Papers (Job Market Paper, Publications, Under Review, Work in Progress) | `_data/research.yml` |
| Home page bio and contact links | `_pages/about.md` |
| Policy writing | `_pages/policy.md` |
| Presentations | `_pages/presentations.md` |
| Teaching | `_pages/teaching.md` |
| CV link | `_pages/cv.md` |
| Sidebar (photo, name, links) | `author:` block in `_config.yml` |
| Top menu | `_data/navigation.yml` |
| Styling for the research list | `_sass/layout/_research.scss` |

To add an abstract to a paper, fill its `abstract:` field in `_data/research.yml`; an "Abstract" toggle appears automatically. To add a figure, put the image in `images/research/` and set `image:` and `image_caption:`.

Edit any file on GitHub (pencil icon) and commit; the site rebuilds in about a minute.
