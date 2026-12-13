# The portfolio website

Live at **https://danidliod.github.io/ai-projects-portfolio/**, served by GitHub Pages from `main` (repo root).
Pages rebuilds within a minute or two of every push to `main`. `.nojekyll` makes Pages serve the files as they are.

`index.html` is a single page: a cover with the project list, and one page per project at `#<id>`
(for example `#imhungry`), with Back and Next buttons, a project strip and arrow-key navigation.
Each project page loads its write-up from `projects/NN-name.md` at view time and renders it with marked
(plus mermaid for diagrams), so editing a write-up and pushing updates the site. No build step.

When the page loads a write-up, it:
- drops the `# title` line and the bold status line under it (the header already shows them);
- drops HTML comments and the `## Media to add` section;
- drops a `.gif` image line and a `▶️ [...](...mp4)` link line (the opening film is already on the cover);
- rewrites `../assets/` to `assets/`, and links to another write-up (`NN-name.md`) to its `#id` page;
- turns a `<p>` that holds only `<img>` tags into a row of screenshots.

## Add a new project
1. Write `projects/NN-name.md` in the same structure as the others: a title, a bold status line, a `>` quote,
   a details table, then The problem, What it does, Architecture (a mermaid diagram), Technologies,
   Deployment, and decisions or challenges. Facts from the code only. No code, keys, addresses or client details.
   Put images in `assets/name/` and link them as `../assets/name/file.png`, so they also work on GitHub.
2. In `index.html`:
   - add an entry to the `P` array, in the order it should appear:
     `{id, t: title, i: logo key, c: [colour1, colour2], s: status, k: 'live'|'wip'|'new', short, tag, ai,
     sc: [['number','label'] ×3], st: [technologies], l: [['Link text','https://…']], gh: 'NN-name.md'}`;
   - add `'id':'NN-name'` to the `FILES` object;
   - draw a logo in the `L` object under the key you used for `i`: viewBox 64×64, flat shapes in white and
     two colours, drawn on the card's gradient background, in the same style as the existing logos.
3. Update the project count in the main heading ("Ten products…") and in the numbers strip under it,
   and add a row to the main-projects table in `README.md` (and the "Products" count above it).
4. Check locally: `python3 -m http.server` from the repo root, open `http://localhost:8000/#<id>`,
   and check the text, the diagram, the arrow keys and that there is no horizontal scroll at 390 px width.
5. Commit and push to `main` (or merge a PR). The site updates within a minute or two.
