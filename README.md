# heyheyitsck.com

Personal website for CK. Built with Hugo, deployed to GitHub Pages.

## Run locally

```bash
hugo server -D
```

The `-D` flag includes draft posts. Open `http://localhost:1313`.

## Create a new blog post

```bash
hugo new writing/my-post-slug.md
```

This uses the archetype at `archetypes/writing.md` to generate frontmatter. Posts are created as drafts by default. Set `draft: false` when ready to publish.

## Everyday edits

Each repeated collection now has one source. Edit the data file, not the individual page templates.

| What to change | Where to edit |
| --- | --- |
| Public role, company, location, and site-wide statistics | `hugo.toml` under `[params]` |
| Current projects and homepage placement | `data/projects.json` |
| Career roles, education, and career skill categories | `data/career.yaml` |
| Descriptions and links for It's CK and Vellumere | `data/houses.yaml` |
| Homepage Scriptorium layers | `data/scriptorium.yaml` |
| Shared epigraphs | `data/epigraphs.yaml` |
| Contact card labels and descriptions | `data/connect.yaml` |
| Reading lists on About and Renaissance | `data/reading.yaml` |
| Domain names, types, and descriptions | `data/domains.yaml` |
| 52 Skills tracker | `data/skills.yaml` |
| Email and external social links | `data/social.yaml` |
| Commonplace quotes | `data/commonplace.json` |
| Long-form About, Career, and Renaissance prose | The matching file in `content/` |

The homepage and inner pages read these same files during the Hugo build. No JavaScript or CMS is required to keep them in sync.

### Projects

Edit `data/projects.json`. Each project has:

```json
{
  "name": "Project Name",
  "type": "Category",
  "status": "active",
  "status_note": "Active. Optional public status or next event",
  "home": "featured",
  "artifact": "52",
  "description": "One or two sentences.",
  "url": "/optional/local/link/",
  "link_label": "Open the project"
}
```

`status` records the real project state: `active`, `queued`, or `waiting`. `home` controls its homepage treatment: `featured`, `compact`, or `queue`. The compact and queued projects live inside the expandable bench. `artifact` is the optional typographic mark beside a featured project. Use the optional `status_note` for a public detail such as the next show date; leaving it out removes that line.

Use `url` for a local or external project link. To reuse a link from `data/social.yaml`, replace `url` with `"social_link": "youtube"` or another key from that file.

### Career

Edit `data/career.yaml` to change roles, dates, descriptions, education, or the career skill categories. The role marked `current: true` gets its title and company from `hugo.toml`, so the career header and current role stay in sync. The introductory career prose remains in `content/career.md`.

### The two houses

Edit `data/houses.yaml` to change the It's CK and Vellumere descriptions, destinations, or link labels. The YouTube entry uses `social_link` so it stays in sync with the rest of the site.

### Shared page content

The homepage Scriptorium summaries live in `data/scriptorium.yaml`. Contact card wording lives in `data/connect.yaml`, while the actual destinations remain in `data/social.yaml`.

Shared quotations live in `data/epigraphs.yaml`. Homepage partials reference their keys directly. In Markdown, use:

```text
{{< epigraph key="craftsmanship" >}}
```

### Reading

Add a title and author under `currently_reading` or `read_this_year` in `data/reading.yaml`:

```yaml
currently_reading:
  - title: "Book Title"
    author: "Author Name"
```

Both reading lists update everywhere from this one entry.

### Skills

Each skill in `data/skills.yaml` has a `name` and a `status`. Available statuses are `explored`, `in-progress`, and `upcoming`. The order in the file controls the numbering on the page.

### Video and image shortcodes

Routine embeds no longer need a block of raw HTML. In Markdown, use:

```text
{{< youtube id="VIDEO_ID" title="Accessible video title" >}}

{{< image src="/images/photo.webp" alt="Describe the photo" width="1000" height="667" >}}
```

For a playlist, replace `id="VIDEO_ID"` with `playlist="PLAYLIST_ID"`.

## Where things live

```text
content/
  _index.md              Landing page (frontmatter only, sections are in partials)
  about.md               /about/ prose and shortcodes
  career.md              /career/ page
  renaissance.md         /renaissance/ prose and shared collections
  connect.md             /connect/ page
  writing/               Essays and notes

data/
  projects.json          Current projects and homepage placement
  career.yaml            Career roles, education, and skill categories
  houses.yaml            The two public houses
  scriptorium.yaml       Homepage Scriptorium summaries
  epigraphs.yaml         Shared quotations
  connect.yaml           Contact card wording
  reading.yaml           Shared reading lists
  domains.yaml           Renaissance domain catalog
  skills.yaml            52 Skills tracker
  social.yaml            Contact and social links
  commonplace.json       Commonplace quotes

layouts/
  index.html             Landing page assembly
  partials/              Shared page sections and collections
  shortcodes/            Markdown-friendly images, video, and data blocks
  writing/               Blog list and single-post templates
  _default/              Base, single, and list templates

static/
  css/style.css          Site styles
  js/main.js             Navigation, reveals, and optional interactions
  images/                Web-ready photos and social sharing assets
  connessione/           Separately built Connessione application
  CNAME                  Custom domain config
```

## Replace photos

Export a web-ready WebP image and replace the matching file in `static/images/`. Keeping the same filename means no template edits are needed. The current photo sizes are documented by their `width` and `height` attributes where they are used.

`social-preview.jpg` is the default Open Graph and Twitter sharing image. A writing post can override it with an `image:` path in its frontmatter.

## Homepage depth and motion

The layered hero is assembled in `layouts/partials/hero.html`. Each `data-depth` value controls how far that layer moves. Positive and negative values create different depths. Keep the values small; the current range is `-0.34` to `0.4`.

Parallax runs only on screens wider than 900px when reduced motion is off. Mobile visitors and anyone requesting reduced motion get the composed static version. All text, images, and links remain usable without JavaScript.

## Deploy

Merge reviewed changes into `main`. GitHub Actions builds and deploys automatically.

The workflow is in `.github/workflows/hugo.yml`. It runs Hugo Extended 0.145.0 with `hugo --minify` and deploys to GitHub Pages.
