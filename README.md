# A Notebook

Personal blog. Static HTML on GitHub Pages, written through a local
editor. One Python file does everything else.

Live: https://qunoot-abdulla.github.io/Blog/

## What it is

No framework. No Node. No database. No build step. No sign-in.
`generator.py` is a local HTTP server that serves a WYSIWYG editor,
writes posts as HTML into `posts/`, regenerates `index.html` and
`posts.js`, and runs `git push` on demand. That's the whole system.

## Run it

    python generator.py

Open http://127.0.0.1:8765/.

The editor lives on localhost only. It is never deployed. Everything
it writes is committed to the repo and served by GitHub Pages.

## The editor

Word-like ribbon: paragraph style, font family, size, bold/italic/
underline/strikethrough, subscript/superscript, text color, highlight,
alignment, lists, indent, link, image upload, undo/redo. Ctrl+B/I/U/K
work as expected. Ctrl+S publishes.

Title and body are both contenteditable. Formatting applies to whatever
text you select — including the title. The title's plain text becomes
the slug; the styled version is stored as `title_html` in the manifest
and rendered on the published page.

Images upload through a file picker, are saved to `static/` with a
timestamped filename, and are inserted inline. Click an image to select
it; press Delete or Backspace to remove it.

Drafts, pins, and tags are toggles on the posting screen. Drafts are
written but not listed on the index or in the feed.

The sidebar lists every post with search and tag filtering. It shows
"Orphan" for `posts/*.html` files that no longer have a manifest entry —
you can delete those directly.

## Files

    generator.py       the tool (local only, gitignored)
    posts.js           manifest — source of truth for the index
    index.html         generated, do not hand-edit
    style.css          bootstrapped once if missing, then yours
    feed.xml           generated when SITE_URL is known
    posts/<slug>.html  generated per post
    posts/<slug>.body.html  the raw body HTML the editor reads back
    static/<file>      uploaded images

`posts.js` and `posts/*.body.html` are written by the editor. Do not
edit them by hand if you plan to keep using the editor — the next
publish will overwrite them. To hand-edit a post, either edit it through
the editor, or edit `posts/<slug>.html` directly and stop using the
editor for that post.

`style.css` is the only file the generator will not touch after the
first run. Everything else it owns.

## Publishing

Every Publish / Apply edits / Delete runs:

    git add -A
    git commit -m "<message>"
    git pull --rebase --autostash
    git push

If any step fails, the files are already on disk. The editor shows
which step failed and what `git` said. Fix and retry from a terminal:

    git add -A && git commit -m "..." && git push

Auth must be cached — SSH key or `credential.helper`. The generator
runs `git` in a subprocess with no TTY, so a prompt will hang and
fail. Verify once in a plain terminal that `git pull --rebase` and
`git push` succeed without prompting.

Commit messages default to `Post: <title>`, `Update post: <title>`,
`Draft: <title>`, `Rename post: <old> → <new>`, or `Delete post: <slug>`.

## Site title and feed

`SITE_TITLE` comes from the folder name. `Blog` → `Blog`.
Any other folder → folder name verbatim.

`SITE_URL` comes from the git remote. A remote of
`github.com:user/repo.git` becomes `https://user.github.io` if
`repo == user.github.io`, otherwise `https://user.github.io/repo`.
If the remote isn't a GitHub URL, `SITE_URL` is `None` and `feed.xml`
is not written.

The feed is Atom, regenerated on every publish. The RSS link in the
site footer appears only when `SITE_URL` is known.

## Images

Uploads go to `static/` with names matching `YYYYMMDD-HHMMSS-<name>.<ext>`.
On every publish and delete, the generator removes any file matching
that pattern that no post references anymore. Anything you drop into
`static/` yourself with a different name is never touched.

## Not included

No database. No backend. No auth. No comments. No analytics. No
newsletter. No framework. No build step.

## If something goes wrong

- **Push failed.** Files are on disk, nothing is lost. Run
  `git add -A && git commit -m "..." && git push` in a terminal.
  Next edit through the editor will work normally.
- **Auth hanging.** `git config --global credential.helper store`
  once, then `git push` from a terminal to cache.
- **Deleted a post by accident.** `git log -- posts/<slug>.body.html`
  finds the last commit touching it. `git checkout <commit>^ --
  posts/<slug>.body.html` restores the file. Re-run the editor with
  the same title to re-add the manifest entry.
- **`posts.js` won't parse.** The regex in `parse_manifest_js` expects
  `export const posts = [...];` with a trailing semicolon. Restore it
  from `git` if you broke it.
- **Orphan in the sidebar.** A `posts/*.html` file exists with no
  manifest entry. Click Delete — the file is removed and the deletion
  pushed. No manifest change needed because there was no entry.