# devinjeon.github.io

Personal homepage, a static page served by GitHub Pages.

- Live: https://hyojun.me
- Résumé lives in a separate repo, served at https://resume.hyojun.me

## Files

- `index.html`
  - Markup, content data (talks, writing) and page logic
- `static/index.css`
  - All styles, light and dark themes
- `static/profile.png`
  - Profile picture (GitHub avatar)
- `static/duck-walking.gif`
  - Walking duck, cropped from the Go-Go! Duck Roulette assets
- `favicon.png`
- `CNAME`
  - Custom domain for GitHub Pages (`hyojun.me`)

## Editing content

- Talks, directed talks and writing are data arrays in `index.html`.
  - `TALKS`, `DIRECTED`, `WRITING`
- Each item has the original title and an English line.
  - `title`: shown as the link
  - `en`: small English line under it
  - `enHref`: optional; turns the English line into a link to an English edition
- English titles follow the English résumé.
  - Items missing from the résumé were translated here.
- `WRITING` is kept newest first.

## Page behavior

- Theme
  - Follows the system setting until the button is used.
  - The choice is saved in `localStorage` (`theme`).
- Writing list
  - Collapsed: two titles in full, the third cut halfway with "Show more".
  - "Show more" and "Show less" animate the height.
- Directed talks
  - Collapsible, animated open and close.
- CrossFit year
  - Counted from August 2025; grows every August.
- Duck
  - Walks along the bottom of the page at a constant 4 px/s.
  - Links to https://hyojun.me/gogoduck/
- Line breaks
  - Forced breaks in the intro (`br.br-wide`) apply on wide screens only.

## Analytics

- Google Analytics 4, measurement ID `G-23YRHKVBTE`
  - Loaded only on the production host `hyojun.me`.
  - Local previews send nothing.
- Naver Analytics (`wcslog.js`) on the same condition.

### Click events

- Every tracked link sends one GA event.
  - Event name: `click`
  - `event_category`: `outbound`
  - `event_label`: the link's label below
  - `transport_type`: `beacon`
- Find them in GA under Events > `click`, broken down by `event_label`.
- A click on the collapsed Writing list only expands it and sends nothing.

### Labels

- Profile
  - `email`: e-mail address
  - `github`: GitHub icon
  - `linkedin`: LinkedIn icon
  - `blog`: blog icon
- Intro
  - `resume`: "here" link to the résumé
- Talks
  - `talk-dan24`
  - `talk-k8s-korea-2022`
  - `talk-ndc19`
  - `talk-ndc18`
- Directed talks
  - `talk-engday2026`
  - `talk-dan25`
  - `talk-engday2024-dns`
  - `talk-deview2023`
  - `talk-k8s-korea-2022-cilium`
- Writing
  - `post-nsml-scheduler-2`
  - `post-nsml-scheduler-1`
  - `post-nsml-k8s`
  - `post-nsml-infra`
  - `post-help-sibling`
  - `post-k8s-network-2`
  - `post-k8s-network-1`
  - `post-k8s-pod`
  - `post-zombie-reaping`
  - `post-docker-deprecation`
  - English edition links add `-en` to the label.
    - `post-nsml-infra-en`
    - `post-k8s-pod-en`
  - `blog-more`: "More on my blog" link
- Other
  - `game-gogoduck`: the walking duck

## Preview

- No build step.
- Serve the folder with any static server and open `index.html`.
  - Relative paths only, so it also works under a sub-path.
- On the home LAN it is registered in the edge proxy (`~/config/optional/home-envoy-proxy`).
  - http://192.168.50.222:8090/home/

## Deploy

- Pushing to `master` publishes through GitHub Pages.
- DNS: `hyojun.me` is a proxied Cloudflare CNAME to `devinjeon.github.io`.
- The same Pages domain also serves project sites under `hyojun.me/<repo>/`.
  - For example `gogoduck` and `gpu-comm-visualizer`
  - So this repo keeps its name and stays public.
- Short links such as `hyojun.me/~resume` are Cloudflare redirect rules, not files here.

## Credits

- Duck sprite: [Ulti (OpenGameArt.org)](https://opengameart.org/content/character-spritesheet-duck)
