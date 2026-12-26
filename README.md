# philipmueller.dev

My personal website: a [Jekyll](https://jekyllrb.com) site and my CV as a PDF.

| Folder | Content |
| --- | --- |
| `site/` | The Jekyll site. Everything in here is published. |
| `site/_posts/` | Blog posts in Markdown. Create `site/_drafts/` for drafts that only `npm run dev` shows |
| `site/_documents/` | Pages at `/documents/<name>`, such as abstracts |
| `site/_data/` | Content that isn't a post: `about.yml` (About page and CV), `tools.yml` (Tools page), `home.yml`, `site.yml` |
| `site/pages/` | Home, Blog, Tools, About, CV and 404 |
| `site/_includes/` | On top: snippets for posts (`image.html`, `video.html`, ...). `layout/` and `components/`: parts of the pages. `posts/`: figures of a single post |
| `site/_sass/` | Styles: `base/`, `components/`, `pages/`, imported in `site/assets/css/main.scss` |
| `site/_plugins/` | Image filters, and the `/blog/<Tag>/` pages |
| `media/` | Original images and videos. Not published |
| `cv/` | Private details for the CV, and the generated PDF. Both are ignored by git |
| `notes/` | To-dos, ideas and unfinished texts. Not published |

## Commands

You need Ruby 3.2 with Bundler and Node 22.12 or newer. Run `bundle install` in `site/` once.

| Command | What it does |
| --- | --- |
| `npm run dev` | Serves the site at <http://localhost:4000> and reloads on changes. Includes drafts |
| `npm run media` | Converts new and changed files in `media/`. Needs ImageMagick, avifenc and ffmpeg |
| `npm run media -- --check` | Lists what needs converting, and served files without an original |
| `npm run cv` | Writes `cv/build/cv.pdf`. Needs Chrome or Edge |
| `npm run build` | Builds the site into `site/_site/` |

## Write a post

1. Create `site/_posts/YYYY-MM-DD-title.md`. Copy the front matter from another post.
2. Put images and videos into `media/<post>/` and run `npm run media`.
3. Use them by their path in `media/` without the extension: `title_image: 'Oskam/title_image'`, or
   `{% include image.html url="Oskam/photo" description="..." %}`. Only animated AVIFs, GIFs and SVGs keep their
   extension, because they are served as they are.

Pages for new tags are created automatically. Commit both the originals and the converted files in
`site/assets/content_compressed/`.

## Update the CV

The CV and the About page use the same `site/_data/about.yml`. The phone number is only in `cv/private.yml`; copy
`cv/private.example.yml` to create it. Entries in `cv_items` replace a position's description in the CV only. Only `npm run cv` reads that file, so the published site can't contain it.

## Add a web app

This repository is called `muelphil.github.io` and has the domain `philipmueller.dev`. So GitHub serves the Pages of
every other repository at `philipmueller.dev/<repository>/`, and redirects `muelphil.github.io/<repository>/` there.

1. In the repository of the app, turn on GitHub Pages. Its build must use `/<repository>/` as its base path.
2. To show it on the Tools page, add it to `site/_data/tools.yml`.

A page of this site must not have the name of such a repository. The page would not be shown.

Before giving up the domain, remove it in the Pages settings of this repository. Then everything is at
`muelphil.github.io` again. Otherwise, those addresses keep leading to the old domain.

## Deployment

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it on GitHub Pages. It can
also be started by hand on the Actions tab. In the repository settings, Pages must use **GitHub Actions** as its source.
