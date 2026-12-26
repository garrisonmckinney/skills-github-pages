# Editing this site

Edit any file on github.com with the pencil button. The live site rebuilds a minute or two after you commit to `main`.

| To change | Edit |
| --- | --- |
| Intro on the homepage | `index.md` |
| Resume, LinkedIn, email, your photo | `_config.yml` (blank ones stay hidden) |
| ATLAS or Coaching | `atlas.md`, `tennis-coaching.md` (`short` shows on the court, `summary` lower on the homepage) |
| About | `about.md` |
| Menu | `_data/nav.yml` |
| Colors, sizes, spacing | the `:root` line in `assets/site.css` |

## Add a project

1. Upload a photo to `assets/projects/`, about 1600 pixels wide and under 500 KB.
2. Open `_projects/project-two.md`, fill it in, and set `published: true`. For later projects, copy that file under a new name.
3. Commit. The project gets its own page and a card on the homepage.

The first two projects by `order` take the left service boxes on the court. With only one project, ATLAS takes the second box and Writing takes the fourth.

## Add a post

Add a file to `_posts/` named like `2027-01-15-my-title.md`, starting with:

    ---
    title: "My title"
    date: 2027-01-15
    ---

## Add your resume

Upload the PDF as `assets/resume.pdf`, then set `resume: /assets/resume.pdf` in `_config.yml`. Keep the same file name when you update it, so old links still work.
