# composer-site

Landing page for [Composer](https://github.com/Shimodos/Composer), a panel for Autodesk
3ds Max that draws composition grids over the viewport, gives hints for the camera and
the decor from the scene, and can have an AI review the finished render. Astro +
Tailwind CSS, deployed to GitHub Pages:
https://shimodos.github.io/composer-site/

```
npm install
npm run dev        # http://localhost:4321/composer-site/
npm run build      # static site in dist/
```

Pushing to `main` builds and deploys the site (`.github/workflows/deploy.yml`).
One-time setup in the repository: Settings → Pages → Source: "GitHub Actions".

## Screenshots and the carousel

Nothing here is drawn by hand. The images in `src/assets/shots`, the slides in
`src/assets/demo` and `public/icon-256.png` are painted by the real panel inside 3ds Max
by `tools/make_shots.ps1` in the Composer repository. To refresh them after a change in
the panel:

```powershell
pwsh ..\Composer\tools\make_shots.ps1
Copy-Item ..\Composer\docs\shots\panel-*.png, ..\Composer\docs\shots\key-dialog.png, ..\Composer\docs\shots\viewport.jpg, ..\Composer\docs\shots\grids.jpg src\assets\shots
Copy-Item ..\Composer\docs\shots\demo\* src\assets\demo
Copy-Item ..\Composer\docs\icon-256.png public
ffmpeg -y -i src\assets\demo\dark-00.jpg -vf "scale=-2:590,pad=1200:630:(ow-iw)/2:(oh-ih)/2:color=0x15171b" public\og.png
```

`src/assets/demo/demo.json` lists the slides of the hero carousel and their captions
(`src/components/Demo.astro`). The slides sit in a ring: the current one in front, its
neighbours peeking out behind it. The ring turns every 3.4 s while it is on screen (the
active dot fills up as a timer), pauses under the mouse, can be dragged left / right with
the mouse or a finger, and a side slide comes forward when clicked. For visitors who prefer
reduced motion only the front slide is shown and slides cross-fade in place.

What is staged in the screenshots: the picture under the grids is the author's own
finished render where 3ds Max shows the viewport, the scene is a camera and a few boxes
placed like the furniture of that render, and the review is a sample written by hand,
not the answer of a model.
