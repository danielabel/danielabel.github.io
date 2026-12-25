# Way of the Tech Lead — project notes

## Stack
Eleventy 3.x static site, deployed to GitHub Pages via GitHub Actions on push to `main`.
Source in `src/`, output to `_site/` (gitignored).

## The author's words are theirs
This is a personal writing site. Never change the author's text without explicit agreement.

- Keep pasted text exactly as given: wording, punctuation, spelling and structure.
- Never introduce em dashes. The author has deliberately removed them from their writing. Convert `\-` escapes from Google Docs to a plain hyphen.
- You may raise issues you can see (a likely wrong chapter number, a broken link, a typo) and say how they could be presented better. Make no decision about content without an explicit conversation.
- Present drafts, descriptions and proposed changes, then stop. Do not edit, commit or push until the author clearly says to. "Any you'd like to tweak?" is not permission.
- If you changed anything, say exactly what, straight away.

## How we work together
- When we are working out a problem, discuss it. Give a view and the reasoning, briefly. Do not jump into doing.
- Ask before any edit or command, and wait for a clear yes. Frustration or "I don't care" is not a yes. Once the author says yes, do it without asking again.
- Do one thing at a time. Finish the current task before raising the next one.
- Don't waffle. Answer exactly what was asked, briefly.
- Don't hide issues. State problems plainly and early, never buried in other text.
- Present solutions as clear lists and grids.
- If the conversation is compacted, say so and say what may have been lost.

## Always preview locally first
Before deploying anything, run the dev server and check it in the browser.
`.claude/launch.json` is already configured — just start the server and visit http://localhost:8080.

```
npm start
```

Note: `.claude/launch.json` uses `npx @11ty/eleventy --serve` directly (not `npm start`) because the preview server's shell doesn't resolve `node_modules/.bin` the same way npm does.

## Never replace third-party widgets with custom code
Do not replace the Beehiiv embed, or any other third-party widget, with a custom HTML/JS implementation. This is a bad choice — third-party APIs change without notice and custom replacements break silently, often in ways that are invisible to the user (e.g. a form that appears to submit but doesn't). Always use the official embed provided by the service.

## No PR workflow
Commit directly to `main`. GitHub Actions handles the build and deploy automatically.

## Site structure

```
.eleventy.js                 ← collections, filters, draft exclusion
.github/workflows/deploy.yml ← builds and publishes on push to main
src/
  index.njk                  ← frontispiece (Lao Tzu quote, site name, nav)
  feed.njk                   ← /feed.xml
  sitemap.njk                ← /sitemap.xml
  robots.njk                 ← /robots.txt
  404.njk                    ← page shown for addresses that do not exist
  way/
    index.njk                ← section listing
    posts/
      posts.json             ← sets layout, tags, section for all posts
      posts.11tydata.js      ← builds each post's description from its first paragraph
      drafts/                ← excluded from production builds
        drafts.json
  work/
    index.njk                ← links out to well-rounded-tech-lead.dev (for now)
    posts/
      posts.json
  _includes/layouts/
    base.njk                 ← HTML shell: titles, meta tags, fonts, CSS link, analytics
    home.njk                 ← extends base; full-screen centred layout
    section-index.njk        ← extends base; section listing layout
    post.njk                 ← extends base; reading layout, article data, previous/next links
  images/
    social-card.png          ← link preview image
    favicon.png, apple-touch-icon.png  ← site icon (the ring from the homepage ornament)
  styles/
    main.css                 ← all styles; design tokens at the top
  _data/
    site.js                  ← title, url, description, author
```

## Opening quote convention
Each post begins with a blockquote — a Tao Te Ching (or similar) epigraph followed by the attribution on the next line. Use markdown blockquote syntax so it picks up the site's blockquote styles:

```markdown
> "Quote text here."  
> – Source, Chapter N
```

Do not write the quote as plain paragraph text.

## Writing a post (The Way)
Drop a `.md` file in `src/way/posts/`. Front matter needs only:

```yaml
---
title: Your title here
date: 2026-05-01
---
```

`posts.json` supplies the layout, tag, and section automatically.

`date` is the day the post goes live. When the text is later rewritten, add `updated: YYYY-MM-DD` below it. The article data and sitemap use both dates.

### Post title convention
`title` is the headline on the site: a **Title Case Phrase**, with no "About:" prefix.

`searchTitle` is what Google and browser tabs show. Start it with the headline, then say plainly what the post is about. Agree the wording with the author. If it is left out, the headline is used.

```yaml
title: "Finding Focus (Finding the Way, part 2)"
searchTitle: "Finding Focus: when your team has too much to do"
```

## Draft workflow — two tiers

**`src/way/posts/drafts/`** — completely excluded from production builds.
Visible at their URL during `npm start`. Use for work in progress you never want accidentally published.

**`draft: true` in `src/way/posts/`** — the post builds and has a public URL (useful for sharing a preview link) but does not appear in the section listing.

## Two sections

| Section | Path | Status | Colour |
|---|---|---|---|
| The Way | `/way/` | Active | Cream — `#f4ede0` |
| The Work | `/work/` | Links to well-rounded-tech-lead.dev | Blue tint when migrated |

## The Work — migration plan
Content currently lives at `well-rounded-tech-lead.dev` (WordPress.com, Personal plan).
When it migrates here, posts go in `src/work/posts/`.

The blue tint colour scheme is already written — just uncomment the block near the top of `src/styles/main.css`:

```css
[data-section="work"] {
  --paper: #e8eef4;
  --paper-deep: #dce6ef;
  --ink: #1e2a35;
  --whisper: rgba(30, 42, 53, 0.45);
}
```

## Always refresh the worktree first
Before starting any work, pull from origin in case other agents have committed changes:

```
git fetch origin && git merge origin/main
```

## GitHub Pages: publishing and custom domain
The repo's Pages source must stay set to **GitHub Actions** (Settings > Pages), so that only `.github/workflows/deploy.yml` publishes the site.

It was once set to "Deploy from a branch". Every push then published twice, the raw repo files and the built site, and whichever finished last won. When the raw files won, every page returned a 404. If the whole site 404s after a push, check this setting first.

The custom domain is also set in Settings > Pages. GitHub ignores a `CNAME` file when a workflow publishes the site, so the repo does not need one.

## Newsletter: Beehiiv
The subscribe form is Beehiiv's official embed script. Do not replace it with custom code (see "Never replace third-party widgets with custom code").

- Form ID: `c57448c1-a19e-4653-ad82-bdcb613abf42`

The form appears on `/way/` (`src/way/index.njk`) and at the bottom of every post (`src/_includes/layouts/post.njk`). A small script in `src/_includes/layouts/base.njk` only gives the embedded frame an accessible title.

## Link style — sitewide pattern
All clickable links use ink colour + fine underline with offset:

```css
color: var(--ink);
text-decoration: underline;
text-underline-offset: 0.25em;
text-decoration-color: rgba(42, 37, 32, 0.25);
```

Hover darkens the underline to full ink. This applies to `.home-nav a`, `.section-back`, `.post-back`, `.post-list a`, and `.post-nav a`.

## Homepage quote animation
The Lao Tzu quote on the homepage animates in word-by-word, grouped by stanza (one line at a time with pauses between). Each `<span class="word">` has an `animation-delay` set in `main.css`. `<br>` tags between stanzas count as child elements and shift the nth-child positions — update delays carefully when changing the quote.

## Design tokens
All in `:root` in `src/styles/main.css`. Section overrides work by setting `data-section` on `<body>` (handled automatically via front matter `section` property).

```css
--ink: #2a2520;
--paper: #f4ede0;
--paper-deep: #ebe1cf;
--whisper: rgba(42, 37, 32, 0.65);  /* do not go lighter: small text needs the contrast */
```
