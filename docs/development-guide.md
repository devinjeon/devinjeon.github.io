# Development guide

Why the page looks and behaves the way it does.
Read this before changing layout, copy or styling.

## Purpose

- A one-page personal homepage.
  - It says who the owner is and points to the work.
  - It is not a résumé. The full career history lives at https://resume.hyojun.me.
- When in doubt, cut.
  - The page should read in under a minute.

## Visual direction

- Minimal and text-first
  - One narrow column with plain headings and lists.
  - No cards, no hero images, no decoration beyond the duck.
- Column placement
  - Centered both horizontally and vertically.
  - Slightly above true center, not dead center.
  - Taller content simply scrolls.
- Width
  - Keep the column narrow (around 42rem).
  - A wider column was tried and read as sprawling.
  - Fix awkward wrapping with the line-break rules below, not by widening.
- Typography
  - Roboto for Latin text, Noto Sans KR for Hangul.
  - Body around 15px on desktop and 14px on mobile.
  - The name and e-mail keep fixed sizes, so they do not shrink with the body text.
- Color
  - Dark theme is a very dark navy, not neutral black.
  - Company names keep their brand hue but toned down (`saturate(0.75)`).
    - No bold and no background highlight.
    - Less saturation than that looked washed out.
  - Secondary text (notes, dates, English lines) uses the muted color.

## Line breaks and wrapping

- Desktop
  - The intro may use forced breaks (`br.br-wide`) so each sentence splits evenly into two balanced lines.
  - Avoid a single dangling word on the last line.
- Mobile
  - No forced breaks; text wraps naturally.
  - `br.br-wide` is hidden at 600px and below.
- `word-break: keep-all` keeps Korean words whole.
- After any copy change, check both desktop and a 375px-wide viewport.

## Content rules

- Language
  - The page is English only. A Korean mode was built and removed; do not reintroduce it.
  - All UI strings are English, including buttons such as "Show more".
- Intro
  - Keep it brief: current company and role only.
  - Earlier employers stay off the page; the résumé covers them.
  - Describe the work as designing and developing the platform, not "building" it.
    - "Build" reads as infrastructure setup.
  - The CrossFit line computes the year from August 2025. Never hard-code the year.
- Talks and writing titles
  - Korean titles stay in Korean as the link text.
  - A small muted English line sits under each one.
  - English wording follows the English résumé when the item exists there. Otherwise translate it naturally, not word for word.
  - When an English edition exists, the English line links to it (`enHref`).
- Talks
  - Talks the owner gave go in `TALKS`.
  - Talks by team members that the owner directed or mentored go in `DIRECTED`.
  - They are shown as a separate collapsible group with a small muted note.
  - Community talks such as Kubernetes Korea Group still count as the owner's talks.
- Writing
  - Newest first, each with a `YYYY-MM` date.
  - Collapsed by default.
    - The first two titles are shown in full.
    - The third is cut at half its length with "..." and a "Show more" button.
    - The cut is across the whole list, not per title.
  - Expanded, the list ends with a "Show less" button.
  - "More on my blog" sits below the list.
- Links
  - Résumé: https://resume.hyojun.me
  - Blog: https://blog.hyojun.me

## Interaction

- Theme
  - An icon button at the top right (moon or sun), not a switch.
  - Keep it small and quiet.
  - The theme follows the system until the user picks one; the choice is saved in `localStorage`.
  - It is applied before first paint, so there is no flash.
- Expand and collapse
  - Animate height and fade on both desktop and mobile.
  - The motion should feel smooth, never jumpy.
  - Guard against double toggles while an animation runs.
- Duck
  - A small pixel duck walks slowly along the bottom of the page, left to right and back.
  - It links to the game at https://hyojun.me/gogoduck/.
  - The speed is a constant pixels per second (currently 4), computed in JS from the page width.
    - A fixed CSS duration makes it fast on wide screens.
  - It sits below the footer, not fixed, so it never covers text on mobile.
  - Keep it small (about 30px tall).
  - It must keep moving even when the OS asks for reduced motion.

## Analytics

- Every outbound link carries `data-event`.
  - A delegated listener sends a GA `click` event with that value as the label.
- Labels follow `talk-*` and `post-*`.
  - English-edition links add `-en`.
  - Header and page links use plain names (`email`, `blog`, `resume`, `blog-more`, ...).
  - Labels must stay unique so links can be told apart in GA.
- GA and Naver Analytics load only on `hyojun.me`. Local previews send nothing.

## Hosting constraints

- Served by GitHub Pages from `main`.
  - The domain is `hyojun.me`, behind a Cloudflare-proxied CNAME.
- Keep the repo name `devinjeon.github.io` and keep it public.
  - It is the Pages user site.
  - Project sites such as `/gogoduck/` and `/gpu-comm-visualizer/` are served under the same domain through it.
  - Renaming the repo, making it private or moving hosting would break those sites.
- Cloudflare tells browsers to cache CSS for 4 hours, and HTML for only 10 minutes.
  - After editing `static/index.css`, bump `?v=` on the stylesheet link in `index.html`.
  - Otherwise returning visitors get the new HTML with the old CSS, and the page renders unstyled.
- `hyojun.me/~*` short links are Cloudflare redirect rules, not files in this repo.

## Mistakes to avoid

- Widening the column to fix a line break.
- Forced line breaks that also apply on mobile.
- Mixed languages in UI strings.
- Brand colors at full strength, bold, or highlighted.
- Long, résumé-like intro text.
- Hiding elements with the `hidden` attribute on items whose CSS sets `display`, without a matching `[hidden] { display: none }` rule.
- Fixed-duration animations whose speed depends on screen width.
- Changing CSS without bumping the cache version.
