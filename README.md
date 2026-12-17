# Unleash Architecture — Interactive Animated Diagram

An interactive, animated SVG diagram of the Unleash architecture. Every
animation is an [Unleash](https://docs.getunleash.io/) feature flag — flip them
in the built-in **Developer Toolbar** (bottom-left) and the left-hand panel shows
which flags are currently enabled.

🔗 **Live:** https://afronski.github.io/animated-unleash-architecture/

## Contents

The deployable assets live in [`public/`](public/):

- **`index.html`** — the interactive page: the diagram, the toolbar, and the
  live flag panel.
- **`diagram.svg`** — the standalone, self-contained diagram. Drop it into any
  project as-is.

## Local preview

Open `public/index.html` directly in a browser — no server required. With no
Unleash configuration present it runs **fully bootstrapped and offline**: flags
resolve from an embedded bootstrap and the toolbar's local overrides, with zero
network calls.

## Connecting to a live Unleash instance

The page reads two build-time values from placeholders in `public/index.html`:

```js
const UNLEASH_API_URL   = '__UNLEASH_API_URL__';
const UNLEASH_API_TOKEN = '__UNLEASH_API_TOKEN__';
```

- **Left as placeholders (local dev / no config):** the client never calls
  `start()`, so there is no network request — the diagram is driven entirely by
  the bootstrap and the toolbar, exactly as in local preview.
- **Replaced at build time:** the deploy workflow substitutes them with the
  **Unleash Frontend API URL** and **token**. The client then calls `start()`,
  fetches live flags, and the diagram reflects real flag state (still overridable
  locally via the toolbar).

To enable the live connection on the deployed site, add to the GitHub repository:

| Kind                              | Name                | Example value                                  |
| --------------------------------- | ------------------- | ---------------------------------------------- |
| **Variable** (Settings → Secrets and variables → Actions → Variables) | `UNLEASH_API_URL`   | `https://<region>.app.unleash-hosted.com/proxy` |
| **Secret** (Settings → Secrets and variables → Actions → Secrets)      | `UNLEASH_API_TOKEN` | a **Frontend** API token                       |

> The Frontend API token is a client-side token by design. Because GitHub Pages
> is public, the injected token is visible in the served HTML — use a Frontend
> token scoped to the project/environment you want to expose, never a server-side
> (admin/client) token. If `UNLEASH_API_URL` is unset, injection is skipped and
> the page deploys in offline bootstrap mode.

## Driven by Unleash feature flags

The page loads the **JavaScript browser SDK** and the **Developer Toolbar**
straight from a CDN as ES modules — no bundler, no build step:

```js
import { UnleashClient }      from 'https://esm.sh/unleash-proxy-client@3.8.0';
import { initUnleashToolbar } from 'https://esm.sh/@unleash/toolbar@1.0.0';
```

The client is [bootstrapped](https://docs.getunleash.io/sdks/javascript-browser#bootstrap)
with the full flag set so `isEnabled()` / `getVariant()` work synchronously on
first paint. The [toolbar](https://www.npmjs.com/package/@unleash/toolbar)
applies overrides in `localStorage`, so flipping a flag re-renders the diagram
instantly. `window.unleash` exposes the client for devtools.

### The flags

Booleans cover the animation controls; one variant flag paces the animation:

```
diagram.focus-{client-api,frontend-api,admin-api,user-input}   // highlight a flow
diagram.walk-wires / diagram.pulse-wires                       // animate every wire
diagram.packets-{client-api,frontend-api,admin-api,user-input} // looping packet streams
diagram.spotlight-{unleash-api,unleash-edge,admin-ui,backend-sdks}
diagram.animation-speed   // variant flag — keys: slow | normal | fast
top.theme-switcher        // release flag — light/dark switcher in the header
```

`top.theme-switcher` shows a light/dark toggle in the page header. It follows
the browser's `prefers-color-scheme` until the user picks a theme, which is then
remembered in `localStorage`. With the flag off, the page stays light.

The panel on the left is a read-only mirror of flag state — the toolbar is the
single control surface.

## Using the diagram in your own project

The diagram is plain SVG with semantic `class` and `data-*` attributes on every
component and wire. Animations are driven by toggling CSS classes — except
traveling packets, which use the browser's Web Animations API (WAAPI) for full
play/pause/seek control.

### 1. Embed it

Drop the contents of `diagram.svg` **inline** into your HTML (don't use `<img>` —
that sandboxes the SVG and blocks CSS/JS from reaching its nodes):

```html
<link href="https://fonts.googleapis.com/css2?family=Sen:wght@400;700;800&display=swap" rel="stylesheet">
<!-- paste the entire <svg>...</svg> from diagram.svg here -->
```

### 2. Call the API

```js
diagram.focus('client-api');     // dim everything except the CLIENT API flow
diagram.clearFocus();
diagram.walk('frontend-api');    // marching-ants on every FRONTEND API wire
diagram.pulseWires('admin-api'); // pulse opacity + stroke on those wires
diagram.pulse('unleash-api');    // glow the Unleash API cloud
diagram.sendPacket('client-api', { duration: 1500, loop: false });
diagram.select('backend-sdks');  // toggle the .selected class on a component
diagram.stopAll();               // halt every animation and remove packets
```

### 3. WAAPI — the packet engine

**WAAPI = Web Animations API.** Every DOM element has an `.animate()` method that
returns an `Animation` object — browser-native, no library:

```js
const anim = packetEl.animate(
  [{ offsetDistance: '0%' }, { offsetDistance: '100%' }],
  { duration: 1800, iterations: Infinity, easing: 'linear' }
);
anim.pause();            // freeze in place
anim.play();             // resume
anim.reverse();          // flip direction
anim.currentTime = 900;  // scrub to half-way (in ms)
await anim.finished;     // resolves when one-shot completes
anim.cancel();           // stop and remove
```

The packet is a `<circle>` whose `offset-path` CSS property is set to the wire's
path data (copied from the wire's `data-d` attribute). Animating `offsetDistance`
from 0% → 100% moves the circle along that path.

### 4. Animation classes you can toggle directly

```js
// On any <path class="wire">:
wire.classList.toggle('walking');   // marching-ants stroke
wire.classList.toggle('pulsing');   // stroke-width + opacity pulse

// On the root <svg class="diagram">:
svg.classList.add('focus-client-api');     // dim non-client wires/components
svg.classList.add('focus-frontend-api');
svg.classList.add('focus-admin-api');
svg.classList.add('focus-user-input');
svg.classList.remove(/* ... */);           // clear

// On any <g class="component">:
g.classList.toggle('selected');     // ring highlight
g.classList.toggle('pulsing');      // glow
```

### 5. Adding a new wire

Add a `<path>` inside `.layer-wires` with these attributes:

```html
<path class="wire"
      data-role="my-flow"
      data-from="source-id"
      data-to="target-id"
      data-d="M100 100 L300 200"
      d="M100 100 L300 200"
      pathLength="1"
      marker-end="url(#arrow)" />
```

`pathLength="1"` normalizes the path for the marching-ants math. `data-d` mirrors
`d` so the packet engine can copy it into `offset-path` without re-serializing.
Mark components related to this flow with `data-related="my-flow"` so focus
dimming works.

## Deployment

Every push to the default branch triggers the
[`deploy`](.github/workflows/deploy.yml) GitHub Actions workflow, which injects
any configured Unleash values and publishes `public/` to GitHub Pages.

> One-time setup: in **Settings → Pages**, set **Source** to **GitHub Actions**.

## Credits

Sen typeface by Bonjour Type, served from Google Fonts. Brand colors verified
from the official Unleash brand guidelines.
