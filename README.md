# Hengyuan Xu — Academic Homepage

A responsive, dependency-free academic homepage prepared for GitHub Pages.

## Preview

```bash
python3 -m http.server 4173
```

Then open <http://127.0.0.1:4173>.

## Publish with GitHub Pages

1. Create a public repository named `xuhengyuan-llm.github.io`.
2. Add `index.html` to the repository root and push it to the `main` branch.
3. In **Settings → Pages**, select **Deploy from a branch**, then choose `main` and `/ (root)`.
4. The site will be available at <https://xuhengyuan-llm.github.io/>.

No build command or third-party dependency is required.

## Updating content

All content, styles, and behavior live in `index.html`:

- Update biography and research interests in `#about`.
- Add publications to `.publication-list`. Set `data-selected="true"` to include a paper in the default Selected view.
- Replace the `To be updated.` placeholder in `#experience` when internship details are ready.
- Update education and public projects in their corresponding sections.
- The portrait currently follows the GitHub profile image at `github.com/xuhengyuan-llm.png`.

## Design

The layout is inspired by [Dongyoon Hahm's academic homepage](https://hahmdy.github.io/) while using independently implemented responsive styles, accessible controls, print styles, and structured metadata.
