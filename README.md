# VisualFlow for SketchUp — Release Notes

Public release notes for VisualFlow for SketchUp.

| File | Purpose |
|------|---------|
| `index.html` | The release notes page (served by GitHub Pages). |
| `CHANGELOG.md` | The same notes in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. |
| `assets/` | Page images (logo / favicon). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is, without a Jekyll build. |

## Publishing with GitHub Pages

This repository (`kelasdrafter/visualflow-release-notes`, public) is the published copy. The plugin
source stays in its own private repository.

One-time setup: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch
`main`, folder `/ (root)`, then **Save**. The page is then live at
`https://kelasdrafter.github.io/visualflow-release-notes/`, with a link per version such as `#v2-1`.

Optional: add a custom domain (for example `releases.example.com`) under **Settings → Pages → Custom domain**.

## Adding a new release

Update **both** files in the same commit, newest version at the top:

1. **`CHANGELOG.md`**: add a `## [x.y] - YYYY-MM-DD` section above the previous one, with
   `### Added`, `### Changed`, and `### Fixed` (leave out empty groups), and add the link line at the bottom.
2. **`index.html`**:
   - Copy one `<article class="release">` block, paste it above the previous release, and set its
     `id` (`v2-2`), version, `<time datetime="...">`, lead sentence, and items.
   - Move `<span class="latest">Latest release</span>` from the previous release to the new one.
3. Commit and push. GitHub Pages updates the site automatically.

Writing guidelines:
- Keep the page plain: no colored labels, icons, or emoji. Section headings are `Added`, `Changed`, `Fixed`.
- Write for users, not developers: describe what changed for them, not how the code changed.
- One change per bullet. For a bug fix, describe the symptom users saw, then what happens now.
- Bold the feature name at the start of a bullet when it helps scanning (`**Import Image:** ...`).
- Never include internal details such as server addresses, keys, or file paths on the build machine.
