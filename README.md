# maitreygram.github.io

Personal website of Maitrey Gramopadhye, built with Jekyll and GitHub Pages.

- **Home page:** `_pages/about.md`
- **Papers:** one file each in `_publications/`. The home page and the Research page are built from the `authors`, `venue`, `result` and `teaser` lines at the top of each file.
- **CV:** replace `CV/PhD_resume.pdf`, keeping the same name.
- **Hiking photos:** add them to `images/hikes/`. Resize them and remove location data first, for example with `exiftool -all= photo.jpg`.
- **Preview:** `bundle install`, then `bundle exec jekyll serve`.

Based on [AcademicPages](https://github.com/academicpages/academicpages.github.io), a fork of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/) by Michael Rose (MIT License, see `LICENSE`).
