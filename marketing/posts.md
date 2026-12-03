# Launch posts for Composer

Media for both: `marketing/promo.mp4` (1600×866, no sound): the slides of the site
carousel (eleven since a0.009), each painted by the real panel inside 3ds Max. To rebuild
it after the slides change (run in Git Bash from the repository root):

```bash
for i in 00 01 02 03 04 05 06 07 08 09 10; do printf "file 'src/assets/demo/dark-%s.jpg'\nduration 3\n" $i; done > list.txt
printf "file 'src/assets/demo/dark-10.jpg'\n" >> list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -vf "scale=1600:-2:flags=lanczos:in_range=full:out_range=tv,fps=30,format=yuv420p" -color_range tv -c:v libx264 -crf 18 -movflags +faststart marketing/promo.mp4
rm list.txt
```

The slides are JPEG files, which are full range; `in_range` / `out_range` bring the clip
to the usual video range, so players do not show it washed out or too dark.

Links sit at the end of each post. Both networks tend to show posts with links to fewer
people, so the X thread keeps the first post free of links and puts them in the reply.

---

## X (Twitter)

A post is limited to 280 characters, and any link counts as 23. The list uses plain
hyphens on purpose: X counts a "•" bullet as two characters.

### Post (with promo.mp4)

Published 2026-11-30: https://x.com/demchenko_a/status/2127430991056695733

```text
I made a free panel for 3ds Max that helps compose a shot before you render it.

- nine composition grids over the camera viewport
- hints from the scene: level the camera, move decor onto a line
- an optional AI review of the render (early days)

Open source, one Python file.
```

### Reply 1

Published 2026-11-30: https://x.com/demchenko_a/status/2127431130026848305

```text
It reads the scene, not a screenshot: how far the plant is from the nearest third, in centimetres, and a button that moves it there. One undo takes it back.

Site and download: https://shimodos.github.io/composer-site/
Code (MIT): https://github.com/Shimodos/Composer

#3dsmax #archviz #python #opensource
```

### Reply 2 (optional, for the curious) — not posted

```text
The grids are painted by a transparent, click-through Qt window kept over the viewport.

Object positions come from the viewport's own matrix: with tilt or shift on a Corona camera a plain pinhole projection is off by tens of pixels.

The tests run inside 3ds Max, headless.
```

### Update: a0.008 and a0.009 (with update-a0009.mp4)

Published 2026-12-03, with the reply under it:
https://x.com/demchenko_a/status/2128588028561989734

Written 2026-12-03. Media: `marketing/update-a0009.mp4` (21 s, no sound), only the slides
of what is new: the shot and its mirror, twice; the crop shrunk, then dragged aside; a
review; a review of one topic and one part of the picture. Built like `promo.mp4`, from
the slides dark-04, 05, 04, 05, 02, 03, 09, 10 with their own durations. The mirror of the
render was seen working with Corona; V-Ray is untried, so the post names Corona only.

```text
Composer for 3ds Max got two updates (a0.009):

- mirror the viewport or the Corona render to see the shot afresh
- AI review by topic: composition, decor, lighting, materials, realism
- review only a part of the picture
- drag the crop around the frame

Free, open source.
```

Reply:

```text
Also new: tell the review what to look at and what to leave alone, click an issue to find its pin on the viewport, and save a review as a file.

Download: https://shimodos.github.io/composer-site/
Code: https://github.com/Shimodos/Composer

#3dsmax #archviz #coronarenderer
```

---

## LinkedIn

The first two lines are what LinkedIn shows before "see more", so they carry the hook.

LinkedIn attaches a link preview card as soon as a URL is typed, and a post can carry only
one attachment: add the video first (the media button, then Next) and type the text after
it, so no card appears.

### Post (with promo.mp4)

Published 2026-11-30 (Oleksiy Demchenko, the 3D profile): https://www.linkedin.com/feed/update/urn:li:activity:7533197879713234944/

Not posted on the developer profile (Aleksey Demchenko).

```text
The render is done, and only now it shows: the horizon is a degree off, the verticals lean, and a side table is cut by the edge of the frame. All of that was visible in the scene before the render started. So I wrote a panel that says it there.

It is called Composer. It draws composition grids over the camera viewport of 3ds Max and reads the scene under them. It is free and open source.

What it does:

• Nine grids inside the render frame: rule of thirds, golden ratio, diagonals, golden triangle, golden spiral, dynamic symmetry, centre cross, your own divisions and a crop. Each in its own colour.
• A crop you can shrink: pick another format, pull the size down and see how the shot could be cut in.
• Camera hints: tilted horizon, converging verticals, lens, height. A button levels the camera or switches on the automatic vertical tilt of a Corona Camera or a Physical Camera.
• Hints for the selected decor: how far it is from the nearest line and power point, in the units of the scene, and a button that slides it there along the floor.
• A check of the whole frame: what the edges cut or touch, and how the objects weigh left against right.
• After the render, if you want it: an AI reviews the finished picture and its remarks appear as numbered pins over the viewport. This part is the newest and still growing: it is built for your own key of Claude, ChatGPT, Gemini, Grok or OpenRouter, and I have not run it against every one of them yet. Everything else works without a key and without a network.
• Interface in English, Ukrainian and Russian, dark and light themes.

A few things I learned on the way. To place a hint over an object you have to project it the way the viewport does: with vertical tilt or shift on a Corona camera the tilt lives in the viewport's matrix as a shear, and a plain pinhole projection from the camera is off by tens of pixels. Every change the panel makes to the scene is wrapped into one undo step, because a button that moves your decor is only safe when Ctrl+Z takes it back. And the five AI services want the same picture and the same question in three different request shapes.

The tests run inside 3ds Max itself, without a window, in 3ds Max 2024 and 2026. The screenshots on the site and the video in this post are painted by the panel the same way, not captured from the screen: the picture under the grids is my own render, the scene is a stand-in of boxes placed like its furniture, and the review in the last slide is a sample, not the answer of a model.

One Python file, no plugins, no installer beyond dragging an .mzp into the viewport. MIT license.

Download and site: https://shimodos.github.io/composer-site/
Code: https://github.com/Shimodos/Composer

#3dsmax #archviz #python #opensource #cgi
```

---

## Checklist before posting

- The site is live: https://shimodos.github.io/composer-site/
- The review has been run only against stand-ins for the services, never against a live
  one, and it is about to be extended. The author chose (2026-11-30) to post before
  checking it, so the posts call it early and "built for" the five services instead of
  saying it works with them. Put the stronger wording back once a real review has run.
- Try a0.007 in your own scene before posting: the grids were seen in a live 3ds Max in
  a0.005, the crop size, the languages and the choice of services were not.
- Watch `promo.mp4` once with your own eyes; three of its frames were checked as images,
  the clip itself was not played.
- The video has no audio track. Both networks accept that.
- The opening of the LinkedIn post is written in your voice: change it if that is not how
  it happened to you.
- After posting, paste the link next to the heading here, as in the Backdrop file. Done
  for the X post, its first reply and the LinkedIn post.
