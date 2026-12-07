# The Museum of Me

An interactive 3D museum about identity, built as a final project.

The exhibition has an entrance hall, six triangular unit rooms — **The Human Mind**, **Typologies**, **The Shadow**, **Brain and Mind**, **Social Influences**, and **Religious and Spiritual Self** — and a final triangular room called **Who Am I?**. It contains 16 exhibits in total, with free movement, floor-plan travel, reflection prompts, and choices for visitors.

Each unit room has its own bright colourway carried by its floor, a 3D centrepiece (a mannequin head, theatre masks, a shadow figure, a brain, a circle of people holding hands, or a cartoon heart), an "Understanding the Unit" wall panel, and a "How It Relates to Me" wall panel with a private reflection prompt. A long red carpet runs the length of the central gallery. The entrance hall holds a **References** exhibit linking to the six source presentations. Each room's slanted walls display the project slide pages as framed, illuminated panels, with pages 1 and 16 shown as smaller framed panels on the entrance hall side walls. The final room holds a 3D question mark and the visitor's own answer to the question of identity.

## Live site

**<https://mozyamer.github.io/museum-of-me/>**

The public site is hosted on GitHub Pages from <https://github.com/MozyAmer/museum-of-me>. It is also saved as a single self-contained file, **`museum-of-me-single.html`**, in the parent folder; that file can be opened directly or uploaded to any static host.

## Run it locally

The museum uses JavaScript modules, so it must be served through a local web server. Opening `index.html` directly with a double-click will not work.

### Easiest on macOS

Double-click **`serve.command`**. It starts a local server and opens the museum in your browser.

### Easiest on Windows

Double-click **`serve.bat`**. It starts a local server and opens the museum in your browser.

### Manual method

From inside this folder, run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Press `Ctrl+C` in the terminal to stop the server.

## Controls

- **W A S D** or **arrow keys** — walk
- **Drag** — look around
- **Click an artwork** or press **E** nearby — open an exhibit
- **M** — open the floor plan
- **Space** — walk faster
- **Esc** — close an exhibit or the floor plan
- On a phone or tablet — use the on-screen joystick and drag to look

Visitor choices and reflections are saved privately in that visitor's browser using `localStorage`. There is no account, backend, or shared visitor database. Clearing browser data resets the visit.

## Publish it as one shareable link

The folder is a completely static website. Any static host will work. The current public copy is on GitHub Pages.

### GitHub Pages (current host)

1. Create a new repository on GitHub.
2. Upload `index.html` (or the single-file build) so it is at the root of the repository.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main`, and choose `/ (root)`.
5. Save, wait for the site to build, then share `https://<username>.github.io/<repository>/`.

### Single-file build

**`museum-of-me-single.html`** contains the HTML, CSS, JavaScript, Three.js, fonts, and favicon in one file. Upload it as `index.html`, or open it directly in a browser. It is the easiest version to email, drop onto a host, or archive.

### Netlify Drop (alternative)

1. Go to <https://app.netlify.com/drop>.
2. Drag the **`museum-of-me-single.html`** file (or the entire **`museum-of-me`** folder) onto the page.
3. Wait for the upload to finish, then claim the site with a free account to keep it online.
4. Copy the generated `https://…netlify.app` link.

> If uploading the folder, drag the folder itself, not a ZIP. The `index.html` must be at the top level.

### Important

- All paths are relative, so the museum works from a subfolder or a custom domain.
- Do not rename `index.html`.
- Use HTTPS hosting (Netlify and GitHub Pages both provide it).
- The visitor's progress stays on their own device; they do not see each other's answers.

## Customize the museum

All exhibition writing is in **`js/content.js`**.

- Change the curator name in `MUSEUM.curator` and in **`index.html`** (`landing__curator`).
- Edit room titles, introductions, exhibit copy, quotes, and interactive prompts in `js/content.js`.
- Change room names, numbering, colourways, and centrepiece types in `js/content.js`.
- Adjust generated wall panels, posters, portraits, and plaques in `js/art.js`.
- Change colours, type, and layout in `css/styles.css`.
- Change triangular room geometry, viewpoints, and walkable areas in `js/layout.js`.
- Adjust 3D architecture, centrepieces, and exhibit placement in `js/museum.js`.
- Rebuild the floor plan in `js/app.js` and style it in `css/styles.css`.

The current poster images are generated in the browser, so the project has no external image dependencies. If personal photos are added later, place them in `assets/` and reference them from the content or poster code.

## Project structure

```text
museum-of-me/
├── index.html          Page shell, landing screen, HUD, and overlays
├── css/styles.css      Full visual design and responsive layout
├── js/
│   ├── app.js          Boot, UI, interactions, progress, sound, sharing
│   ├── content.js      All room and exhibit writing
│   ├── museum.js       Three.js scene, movement, collisions, raycasting
│   ├── layout.js       Floor plan, viewpoints, walkable areas
│   └── art.js          Generated posters, plaques, signs, and textures
├── assets/             Local fonts and favicon
├── vendor/             Local Three.js dependencies
├── serve.command       Mac local-server shortcut
└── serve.bat           Windows local-server shortcut
```

## Browser support

Built for current versions of Chrome, Safari, Edge, and Firefox with WebGL enabled. A clear fallback message appears when WebGL is unavailable.
