# Blog

Personal blog. Static HTML on GitHub Pages.

Live: https://USERNAME.github.io/Blog.github.io/

## Publishing

Local tools (not published, gitignored):

- `generator.html` — write posts in the browser
- `publish-helper.py` — commits, rebases, pushes on request

Three terminals at the repo root:

    python3 -m http.server 8000      # serve, for the folder picker
    python3 publish-helper.py        # git push on POST /publish

Then open http://localhost:8000/generator.html, pick the repo folder,
write a post, click **Write files**. It writes `posts/<slug>.html`,
regenerates `index.html` and `posts.js`, and asks the helper to push.
Live in ~30–60 s.

Manual publish, if the helper is down:

    git add -A && git commit -m "Post: <title>" && git push

## Layout

    index.html        generated, do not hand-edit
    style.css
    404.html
    posts.js          manifest; `export const posts = [...]` (strict JSON)
    posts/*.html      generated per post

`posts.js` is the source of truth for the index. The generator rewrites
it on every publish; hand-edits are fine but will be overwritten.

## Deliberately not included

No database, backend, auth, comments, online admin panel, framework,
analytics, monetization, or newsletter. This is a blog. It serves HTML.

## Recovery

- Push failed? Files are on disk. `git add -A && git commit -m "…" && git push`.
- Conflict from editing elsewhere? Helper aborts its rebase cleanly.
  Resolve with `git pull --rebase` in a terminal, then push.
- Lost `posts.js`? Every entry is in `posts/*.html`; rebuild by hand if needed.
- Deleted a post by accident? `git log -- posts/<slug>.html` finds the last commit
  that touched it; `git checkout <commit>^ -- posts/<slug>.html` restores the file.
  Re-run the generator with the same title to re-add the manifest entry.