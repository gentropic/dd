# SPEC-dd

**`@gentropic/dd` — a container runtime for installable PWAs.**

## 1. Concept

`dd` is a container runtime for installable Progressive Web Apps. It runs on any static HTTP host (GitHub Pages, Cloudflare Pages, a localhost server on a phone) and turns a single origin into a substrate on which multiple independent PWAs can be published as images and run as containers, each installable side by side.

The runtime intercepts container network requests via a service worker, serves virtual responses (HTML, manifest, icons, assets) from IndexedDB-stored images, and bootstraps new containers via a small fallback page that runs on first contact. There is no backend, no build step, no per-container disk artifacts on the host.

The name is a tip of the hat to `dd(1)` — we are, after all, managing and loading disk images, even if the disks in question live in IndexedDB and the bytes are PWAs.

The technique exists in the negative space between several known mechanisms — the GitHub Pages 404 SPA-routing trick (rafgraph, 2016), dynamic client-side web app manifests (Progressier, alshakero, Basset), service worker virtual responses from IDB, and multi-scope SW registration. None of those individually is novel; the assembly as a container runtime abstraction — with a portable image format, multiple installable side-by-side guests on a single static origin, and a capability-gated host-call interface — appears to be uncommon, and the framing as a container runtime is fresh language.

A working three-file proof of concept exists at `github.com/endarthur/four_hundred_and_four_pwas`. This spec supersedes it.

`dd` is a sibling to `gentropic/hyper` (the PWA storage inspector and recovery tool). They cohabit the GCU stack but are deliberately separate projects — see §16.

## 2. Terminology

| Term | Meaning |
|------|---------|
| **runtime** | The service worker (`dd.js`). One physical script, registered once per container scope. Each registration is an instance of the runtime serving a single container. |
| **bootstrapper** | The HTML page served when a container's URL first hits the host with no runtime yet attached. On GitHub Pages this is `404.html`; on other hosts it can be a configurable fallback page. |
| **image** | The container's filesystem and metadata, addressable by id. Exists in two forms: as a portable archive (a `.zip` containing `dd.json` at the root) and as an unpacked record in IDB. Immutable once published. |
| **container** | A running instance of an image. Exists when the runtime is registered for a scope and a browser tab or installed-PWA window is rendering the guest. |
| **container scope** | The URL prefix `<base>/c/<id>/` where a container runs. Also the SW registration scope. |
| **image manager** | The administrative UI for publishing, listing, exporting, and removing images. Reference implementation lives at the host root (`index.html`). |
| **host** | The dd origin itself — the manager, the bootstrapper, the runtime context. Privileged: reads/writes all images and storage. |
| **guest** | What runs inside a container. Trusted-mode guests run at the host origin; strict-mode guests run in a sandboxed iframe with an opaque origin. |
| **host call** | A `postMessage`-mediated request from a strict-mode guest to the host, used for capability-gated services (notably scoped persistent storage). |

## 3. Repository layout

```
gentropic/dd/
├── README.md           — user-facing overview
├── SPEC.md             — this document
├── LICENSE             — MIT
├── index.html          — reference image manager UI
├── 404.html            — bootstrapper (named per the GH Pages convention; it's the runtime bootstrapper conceptually)
├── dd.js               — the runtime service worker
├── shell.html          — strict-mode outer shell template
├── examples/
│   ├── hello/          — minimal trusted image (source directory)
│   ├── hello.zip       — packed version of `hello/`
│   ├── isolated/       — minimal strict image demonstrating host calls
│   └── isolated.zip
└── docs/
    ├── boot-flow.md
    ├── image-format.md
    ├── isolation.md
    ├── host-calls.md
    └── gcu-integration.md
```

On GitHub Pages, the bootstrapper must be served for unknown paths. The GH Pages convention is `404.html`, and the file is named that directly — no build step or copy ceremony. An HTML comment at the top documents that this file is the runtime bootstrapper conceptually; the filename is just GH Pages' shape. On hosts with proper rewrite support (Cloudflare Pages, Caddy, self-hosted), point the not-found handler at `/404.html` or rewrite to taste.

## 4. Boot flow

```
User visits <base>/c/<id>/...

  ┌─────────────────────────────────────────────────────────────────┐
  │ Is the runtime already serving this container's scope?          │
  │                                                                 │
  │ YES → runtime handles fetch → image served from store → done.   │
  │                                                                 │
  │ NO  → host returns 404.html (via GH Pages' 404 mechanism or     │
  │       the host's not-found handler)                             │
  │       ↓                                                         │
  │       bootstrapper runs:                                        │
  │         1. parse <base> and <id> from location.pathname         │
  │         2. open IDB, check if image <id> exists in `images`     │
  │            ├─ exists →                                          │
  │         3. check sessionStorage attempt counter (see §10)       │
  │         4. register dd.js with scope <base>/c/<id>/             │
  │         5. await activation                                     │
  │         6. fire sentinel probe to verify interception           │
  │         7. location.reload() — runtime takes over from here     │
  │            └─ missing → switch to install mode (see §4.1)       │
  └─────────────────────────────────────────────────────────────────┘
```

The path segment `/c/` replaces the PoC's `/apps/`. Short, container-flavored, and avoids semantic collision with app-store path conventions.

### 4.1 Install from a shared link

When the bootstrapper finds no image record for the requested id, it does not error — it switches to install mode. The page renders:

- A short message: *"Container `<short-id>` isn't installed on your dd yet. If you have its zip, drop it here to install."* (`<short-id>` is the first 8 chars of the requested hash, per §6.5.)
- A drop zone and file picker (`accept=".zip"`).
- A secondary link to `dd.gentropic.org/` (the manager) for users who landed here by accident.

On zip drop or file selection:

1. Validate per §6.3 (well-formed zip, `dd.json` present, schema check, path-traversal guard, size caps).
2. Compute the content hash per §6.7.
3. **If the computed hash matches the URL id:** write the image record and the `gcu:img:<id>` marker (same code path as the manager's publish), then continue with the normal bootstrap flow (steps 3–7 in §4 above).
4. **If the hash does not match:** refuse and explain in plain language — *"The zip you dropped is a different container (`<short-of-dropped>`) than the URL requests (`<short-of-requested>`). It's still a valid dd image; would you like to install it from the manager instead?"* with a link to `dd.gentropic.org/`.
5. **If the dropped file isn't a valid dd image:** show the structured §6.3 error inline.

A trusted-mode image installed via this flow still requires the §11 consent dialog before the record is written. The flow is otherwise unchanged from the manager's zip-upload path; it just happens at the container's URL rather than at the manager's.

This makes `dd.gentropic.org/c/<hash>/` a complete content-addressed install handle: a URL anyone can share, with a paired zip anyone can verify and install.

## 5. IndexedDB schema

Database name: `gentropic-dd`, version 1.

| Store | Key | Value |
|-------|-----|-------|
| `images`  | `id` (content hash, lowercase hex sha256) | `{ id, createdAt, manifest, files }` — see §6 for `manifest` schema; `files` is `{ [path: string]: Blob }` keyed by archive-relative path (no leading slash). `id` is derived from the file tree contents per §6.7. |
| `storage` | `${id}:${key}` | `{ value }` — per-container scoped persistent storage, accessed by strict-mode guests via host calls. |

The `images` record is the unpacked form of an image archive. Storing files unpacked (as Blobs in IDB) means the runtime serves them without per-request decompression. Repacking back to a zip happens on export.

## 6. Image format

A dd image is portable as a plain `.zip` archive. Identification is by content: **a zip is a dd image if it contains `dd.json` at the archive root.** No custom file extension is involved. MIME type is `application/zip`; a server that wants to be specific may use `application/vnd.gentropic.dd+zip` as a recommendation, but it's not required for ingestion.

This decision trades a small aesthetic loss for a meaningful UX win: every OS, file manager, email client, and chat service handles `.zip` natively. Browser file pickers can use `accept=".zip"`. Users can inspect archives with any zip tool before importing.

### 6.1 Archive structure

```
example.zip                        — plain zip
├── dd.json                        — required, at archive root (identifies it as a dd image)
├── index.html                     — required, entry point (filename configurable)
├── icon-192.png                   — optional, real icons override generated ones
├── icon-512.png                   — optional
└── assets/                        — arbitrary files referenced from the entry point
    ├── style.css
    └── data.json
```

All paths in the archive are relative to the archive root and do not start with `/`. The runtime serves any file at `<scope>/<archive-path>` for sub-resource requests.

### 6.2 Manifest schema (`dd.json`)

```json
{
  "spec": 1,
  "name": "Hello dd",
  "shortName": "Hello",
  "themeColor": "#7a4dff",
  "iconText": "H",
  "isolation": "strict",
  "entryPoint": "index.html",
  "icons": [
    { "src": "icon-192.png", "sizes": "192x192" },
    { "src": "icon-512.png", "sizes": "512x512" }
  ]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `spec` | yes | Integer schema version. v1 is `1`. Runtime refuses unknown values. |
| `name` | yes | Display name. Used for the PWA manifest `name`. |
| `shortName` | no | PWA `short_name`. Falls back to `name` if absent. |
| `themeColor` | yes | CSS color string. Used in PWA manifest `theme_color` and as the fallback icon background. |
| `iconText` | no | One or two characters used to render the fallback canvas icon. Required if `icons` is absent. |
| `isolation` | yes | `"trusted"` or `"strict"`. See §9. |
| `entryPoint` | yes | Archive-relative path to the HTML entry point. Typically `index.html`. |
| `icons` | no | Array of icon descriptors pointing at files inside the archive. Each entry needs `src` and `sizes`. If omitted, fallback icons are generated from `iconText` + `themeColor`. |

Unknown fields are preserved (round-trip safe on import/export) but ignored by the runtime in v1.

### 6.3 Ingestion validation

Before storing an image, the manager must:

- Verify the archive is a well-formed zip.
- Verify `dd.json` exists at the archive root and parses as JSON. (Absence is a clear "not a dd image" error, not a validation failure.)
- Verify the manifest matches the schema: `spec`, `name`, `themeColor`, `isolation`, `entryPoint` present and well-typed.
- Verify `spec` is supported. v1 supports `spec: 1`.
- Verify `themeColor` is a syntactically valid CSS color (hex `#rgb`/`#rrggbb`, `rgb()`/`rgba()`, or a recognized named color). The rendering layer (§11.1) trusts this validation when it writes the value into a `style` attribute or CSS variable.
- Verify `iconText`, if present, is 1–2 characters of plain text.
- Verify `isolation` is exactly `"trusted"` or `"strict"`.
- Verify the `entryPoint` file exists in the archive.
- If `icons` is present, verify each `src` exists in the archive.
- Reject path traversal: no entry name may contain `..`, no entry may start with `/`.
- Cap total uncompressed size at 50 MB.
- Cap entry count at 1000.

These checks live in a shared helper used by all ingestion paths. Failure produces a structured error the manager can render.

### 6.4 Ingestion paths

The image manager supports two paths, both producing the same internal IDB record:

1. **Inline HTML.** User pastes HTML into a textarea, fills out name/color/isolation. The manager synthesizes a manifest, packages the HTML as `files['index.html']`, and writes the record. No zip is involved. Targets the Vivarium / Patchbay / teen-makers workflow.

2. **Zip upload.** User drops a `.zip` onto the manager (or picks one through a file input). The manager unzips it in-browser using JSZip, validates per §6.3, and writes the record. Targets the `@gcu/build` / Auditable Works / external-tooling workflow. JSZip was chosen over a hand-rolled `DecompressionStream` + central-directory parser for v1 to inherit a mature implementation's bug-hunt history; the ~100 KB cost is acceptable for the manager (it does not load into containers).

Both paths compute the image id as a content hash over the file tree (see §6.7). Importing the same content twice is idempotent: the second import notices the id already exists, surfaces the existing record ("this image is already installed as `<name>`"), and writes no duplicate. Editing any byte in any file produces a new hash, hence a new id, hence a separate image — the original record is untouched.

### 6.5 Export

The image manager exposes a per-image "Download as zip" action. It re-zips the IDB record:

- `dd.json` is the stored `manifest` serialized as JSON.
- Each entry in `files` becomes a zip entry at the same archive-relative path.
- The output is offered as a download with filename `<slug>-<short-id>.zip` where `<slug>` is a kebab-case of `name` and `<short-id>` is the first 8 characters of the content hash id.

Export is byte-stable: round-tripping `import → export` produces an archive with the same logical content (path set and bytes), though zip-level details (compression level, ordering, timestamps) may differ.

### 6.6 Carrying data

Because the archive can include arbitrary files, images can ship data alongside code. A guest can `fetch('data.json')` (relative to its scope) and the runtime serves it from `files['data.json']`. This makes an image a self-contained code + data bundle — useful for static atlases, cached datasets, flashcard decks, and notebook outputs.

### 6.7 Canonical content hash (image id)

The image id is a content hash over the **file tree**, not the zip bytes. Zip-encoding details — compression level, entry ordering, timestamps, central-directory layout — vary across packers and would break content addressing if hashed directly. Two archives whose unpacked file trees are identical must produce the same id.

Algorithm:

1. Collect every file in the archive as a `(path, bytes)` pair, including `dd.json`. Paths are archive-relative with no leading slash, exactly as they appear in `files[*]`.
2. For each file, compute `sha256(bytes)` and lowercase-hex-encode it.
3. Sort the pairs by `path` in **Unicode code-point order** (the default `Array.prototype.sort()` comparison on JavaScript strings).
4. Build the canonical manifest as the UTF-8 byte concatenation of `<path>\t<hex-sha256>\n` lines, in sorted order. The trailing newline on the last line is included.
5. The image id is `sha256(canonical-manifest)`, lowercase hex (64 chars).

This is computed using SubtleCrypto in the browser. SubtleCrypto requires a secure context, which dd already requires (service workers need it too).

Two consequences worth being explicit about:

- **The URL `dd.gentropic.org/c/<id>/` is a content-addressed install handle.** Anyone with the URL and the matching zip can install and run the container. The recipient's dd verifies the zip hashes to the requested id before installing — see §4.1 for the install-from-shared-link flow.
- **Round-tripping export → import preserves the id** (§6.5 export only depends on `manifest` and `files`, both of which are part of the canonical hash input; zip encoding differences in the re-exported file don't affect the hash because the hash is over the tree, not the zip).

## 7. The runtime

Routing within a registered scope `<base>/c/<id>/`:

```
fetch event arrives
  → derive id from registration scope
  → compute relativePath = url.pathname after the scope prefix
  → branch:

    relativePath === '__dd/alive'            →  sentinel response (see §10)
    relativePath starts with '__dd/host/'    →  host-call broker (strict mode, see §9)
    relativePath === 'manifest.webmanifest'  →  generated PWA manifest from image manifest
    relativePath === 'icon-192.png'          →  icon (from files if present, else generated)
    relativePath === 'icon-512.png'          →  icon (from files if present, else generated)

    navigation request                       →  in strict mode: serve shell.html with sandboxed iframe
                                                in trusted mode: serve files[manifest.entryPoint] directly
    relativePath in image.files              →  serve files[relativePath] with appropriate Content-Type
    otherwise                                →  network passthrough
```

The manifest filename should be `manifest.webmanifest` (correct MIME, fewer browser quirks than `.json`). Generated PWA manifest:

```json
{
  "id": "<scope>",
  "name": "<image.manifest.name>",
  "short_name": "<image.manifest.shortName or name>",
  "start_url": "<scope>",
  "scope": "<scope>",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "<image.manifest.themeColor>",
  "icons": [
    { "src": "icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

Setting `id` to the scope path is what makes each container a distinct installable entity in Chrome/Edge. Without it, all dd-published PWAs collapse into a single install record.

**Fallback icon generation.** When the manifest does not provide matching `icons` entries, the runtime renders a canvas-based fallback for both `icon-192.png` and `icon-512.png` requests. The two sizes are produced by the same algorithm, parameterized by canvas dimension:

1. Create an `OffscreenCanvas(size, size)`. Fill the entire canvas with `manifest.themeColor`.
2. Render `manifest.iconText` (1–2 characters, validated at ingestion) centered:
   - Font: `bold ${Math.round(size * 0.55)}px system-ui, sans-serif`.
   - `textAlign: 'center'`, `textBaseline: 'middle'`.
   - Fill color: white (`#ffffff`) if `themeColor` is dark, black (`#000000`) if light. Compute relative luminance from `themeColor` using the standard sRGB formula; threshold at 0.5.
3. Encode as PNG via `canvas.convertToBlob({ type: 'image/png' })` and serve with `Content-Type: image/png`.

Generated icons are computed on demand per request (small, fast, cacheable by the browser via standard HTTP caching). No need to materialize them at publish time.

For sub-resource serving, Content-Type comes from a small file-extension lookup table (html, css, js, json, png, jpg, webp, svg, woff2, ...). Unknown extensions get `application/octet-stream`.

The runtime must cache the IDB connection across fetch events. The PoC opens and closes the DB on every fetch, which is wasteful under burst load. Hold a single `dbPromise` at module scope.

On `install`, the runtime calls `self.skipWaiting()`. On `activate`, it calls `self.clients.claim()`. Rationale: dd holds no in-SW state worth preserving across an update, and installed PWAs rarely close — without `skipWaiting`, an updated `dd.js` would sit in the waiting slot indefinitely for any user who keeps their PWA window open. The same `dd.js` script URL is registered against N independent container scopes, and each scope's update check fires on its own cadence (per navigation, capped at 24h by the SW spec). All N registrations eventually converge to the latest `dd.js`, but propagation is non-atomic — see §15 for the schema-stability constraint this implies.

## 8. GCU stack integration

`dd` participates in the GCU stack's storage-discovery conventions (used by `gentropic/hyper`, the storage inspector and recovery tool) so it can be identified, displayed, and selectively cleaned without special-casing. Two markers are involved.

### 8.1 Runtime registration (`gcu:tool:dd`)

`dd` is itself a GCU tool. On each load of the host page (the image manager `index.html`) it writes a single localStorage entry declaring itself:

```js
localStorage.setItem('gcu:tool:dd', JSON.stringify({
  name: 'dd',
  version: '0.1.0',
  storageKeys: {
    idb: ['gentropic-dd'],
    localStoragePrefix: 'dd:',     // any internal LS keys, excluding gcu:* markers
    cacheNames: [],                 // none in v1
    swScopes: ['/'],                // per-container scopes nest under this (on the canonical dd.gentropic.org subdomain)
  },
}));
```

Re-written on every boot so the version stays current. The bootstrapper does *not* write this — it runs only when a container is being launched, not on the host page. The manager owns this marker.

### 8.2 Image registration (`gcu:img:*`)

Each published image gets its own marker keyed by image id:

```js
localStorage.setItem('gcu:img:' + imageId, JSON.stringify({
  spec: 1,
  id: imageId,
  name: '<manifest.name>',
  isolation: 'trusted' | 'strict',
  runtime: 'dd',
  scope: '/c/<id>/',
  storageKeys: {
    idbDb: 'gentropic-dd',
    idbImageStore: 'images',
    idbImageKey: imageId,
    idbStorageStore: 'storage',
    idbStorageStorePrefix: imageId + ':',
  },
  createdAt: '<ISO 8601>',
  sizeEstimate: <bytes>,
}));
```

Written by the image manager on successful publish (whether via inline HTML or zip upload). Removed by the manager when the image is deleted.

The `runtime` field identifies which runtime owns this image. This matters if alternative runtime implementations are ever deployed on the same origin — `hyper` can group images under their owning runtime.

The `storageKeys` block tells `hyper` exactly what to remove to fully delete this image — no special-case knowledge of dd's internals required. Note `idbStorageStore` is explicit (rather than inferring "the store named `storage`") so the marker stays self-describing: a future runtime with a differently-named storage store, or with multiple storage stores per image, can still be cleaned by hyper without code changes on the hyper side.

### 8.3 Size budget

Each `gcu:img:*` entry is ~200 bytes typical. 1000 images is ~200 KB of localStorage, well under the typical 5-10 MB origin limit. If pressure ever becomes a concern, dd can switch to an aggregate `gcu:img-index` entry with per-image detail in IDB; not a v1 problem.

### 8.4 Hyper-side consumption

The existing `hyper` inspector reads all `gcu:tool:*` and `gcu:img:*` entries on load. With both conventions in place, it can offer:

- **Per-image cleanup.** Drop the `gcu:img` entry, delete the matching IDB record from `images`, scan and remove `${id}:` keys from `storage`, unregister the SW registration for `scope`.
- **Runtime-wide cleanup.** Standard `gcu:tool` cleanup, plus iteration through all `gcu:img:*` entries with `runtime: 'dd'`, cleaning each.
- **Display separation.** Curated GCU tools shown in one section; user-published containers shown in another. Containers can be grouped by their `runtime` field if alternative runtimes ever coexist.

dd does not need to know how `hyper` renders this. It just publishes the markers and keeps them in sync.

### 8.5 Diagnostic logging (`gcu:log:dd`)

dd may optionally write to `gcu:log:dd` per the existing GCU log convention (bounded ring, 500 bytes per entry, 50 entries) for boot events, errors, and notable state changes. Useful for debugging via `hyper`'s diagnostics view, not required.

## 9. Isolation modes

The `manifest.isolation` field declares which mode a container runs in. Set at publish time, baked into the image, not changeable afterward (would change the install identity).

### 9.1 Trusted mode (default)

- Runtime serves `files[entryPoint]` directly as the navigation response.
- The guest runs at the host origin and has full same-origin access — including the shared `gentropic-dd` IDB.
- **No isolation from other containers.** Any guest's JavaScript can read, modify, or destroy any other image or storage record.
- Appropriate for:
  - self-published test images
  - maker workshop outputs where the publisher trusts all guests
  - the reference image manager itself
  - **GCU tools that legitimately need host-level access**, e.g. a `hyper` build packaged as a dd image so users can do full storage forensics on the dd subdomain without dd having to ship hyper natively. This is the design seam through which other GCU tools cohabit the dd runtime: most containers run sandboxed in strict mode; a few `--privileged` tools administer the runtime itself.
- Because trusted mode grants full origin access, the image manager must require explicit consent before publishing a trusted-mode image — see §11.

Analogue: a shared-namespace container, like Docker with `--privileged --pid=host`. Convenient, but no security boundary.

### 9.2 Strict mode

- Runtime serves `shell.html` as the navigation response. The shell carries the `<link rel="manifest">` so install/PWA semantics happen at the outer level.
- The shell contains a full-viewport `<iframe srcdoc="...">` with the entry-point HTML inside and two security-relevant attributes:
  - `sandbox="allow-scripts allow-downloads allow-popups allow-popups-to-escape-sandbox allow-forms"` — JS execution plus the tokens needed for common UX (save a file, open an external link, submit a form). Deliberately omits `allow-same-origin` so the iframe runs in a unique opaque origin, and omits `allow-modals` (alert/confirm/prompt is bad UX) and `allow-top-navigation` (no escape into the host).
  - `allow="clipboard-write; web-share; fullscreen; autoplay"` — Permissions Policy delegation for four low-risk gesture-gated features. The guest calls these APIs directly using its own user activation. A `postMessage` host-call proxy would fail for gesture-gated APIs anyway: user activation does not propagate across `postMessage` boundaries (the experimental Capability Delegation API exists but is Chrome-only and limited to a few capabilities), so by the time the shell's handler ran, no activation would be in scope.
- The opaque origin means the iframe cannot:
  - read or write any IDB on the host origin (including its own image record)
  - read or write cookies, localStorage, or sessionStorage at the host origin
  - access the parent frame's DOM
  - register its own service worker
- The shell exposes a `postMessage`-mediated capability API to the guest for things the iframe genuinely cannot do itself — see §9.3 (host calls) and §9.4 (deferred capabilities, with rationale for why most belong on the Permissions Policy or image-manifest paths rather than the host-call path).
- Sub-resource fetches from inside the sandboxed iframe still hit the runtime (the iframe URL is within the scope), so the guest can `fetch('data.json')` and get its own bundled data.

Analogue: a sandboxed container, like gVisor or a Firecracker microVM. Strong isolation at the cost of needing explicit capability grants for anything beyond pure computation.

### 9.3 Host call protocol (strict mode only)

The shell listens for `message` events from the iframe and brokers calls to host capabilities. Each host call is scoped to the guest's container `id` automatically — guests cannot forge a different id because the shell knows its own scope.

```js
// guest → shell
window.parent.postMessage({
  dd: 1,
  id: <request-id>,
  call: 'storage.set',
  args: { key: 'highscore', value: 42 }
}, '*');

// shell → guest
{ dd: 1, id: <request-id>, ok: true, result: { ... } }
// or
{ dd: 1, id: <request-id>, ok: false, error: 'message' }
```

Initial host-call set for v1:

| Call | Effect |
|------|--------|
| `storage.get(key)` | Read from `storage` IDB store under composite key `${id}:${key}`. |
| `storage.set(key, value)` | Write. Values are JSON-serializable. |
| `storage.delete(key)` | Delete. |
| `storage.list(prefix?)` | List keys under this container, optional prefix filter. |
| `display.setTitle(title)` | Relay to outer `document.title`. |
| `display.setThemeColor(color)` | Relay to outer `<meta name="theme-color">`. |

Host calls are explicitly *not* a general RPC bus. Each call is a single capability the host has decided to grant. New capabilities require an explicit addition to the broker.

### 9.4 Deferred capabilities

Capabilities considered for v1 and explicitly deferred, recorded so future contributors know these are known gaps rather than oversights. Most belong on the Permissions Policy path (delegate via `allow="..."` and let the guest call the API itself) or the image-manifest path (declared opt-in with a manager-side consent flow) rather than the host-call path.

| Capability | Why deferred | Future path |
|------------|--------------|-------------|
| Notifications, Push | Opaque-origin iframes can't register usefully. A host-call proxy would surface notifications as "dd.gentropic.org," which is misleading. | Per-container origin isolation (§9.5) makes this work natively; a permission-mediated, container-labeled host call is a fallback. |
| File picker (`<input type=file>`, `showOpenFilePicker`) | In-iframe pickers work today for memory-held files. A host-call `file.pick(...)` for files that the host should persist/associate with the container is a v2 design question. | Image-manifest opt-in for File System Access API delegation, or a dedicated `file.pick` host call returning a Blob. |
| Clipboard read | Delegatable via `allow="clipboard-read"`, but the resulting permission prompt says "dd.gentropic.org" — origin-confusing for guests. | Per-container origin isolation, or accept the UX cost and delegate later. |
| Camera, microphone, geolocation, USB, Serial, Bluetooth, MIDI, NFC, payment request, display capture, screen wake lock | Each is delegatable via `allow="..."` but each adds an origin-confusing permission prompt and meaningful UX surface; none has a clear v1 use case. | Image-level opt-in in `dd.json` (e.g. `"permissions": ["geolocation"]`) so authors declare what they need, the manager shows consent at install time, and the shell sets the appropriate `allow="..."` tokens at runtime. |

The pattern to apply when adding any of these later: prefer Permissions Policy delegation (the guest gets its own activation context) over a host-call proxy (which would lose activation across the postMessage boundary). Reserve host calls for things only the host can do — touching its own IDB, mutating its own DOM, registering its own SW.

### 9.5 Origin-isolated mode (future direction)

True per-container origin isolation requires each guest to live at a distinct origin, which means wildcard subdomains (`<id>.dd.gentropic.org`). This needs:

- wildcard DNS
- wildcard TLS certificate
- a host that supports both (Cloudflare Pages + Workers, or self-hosted Caddy)

Out of scope for v1. Note in the README as the v2 / production-grade target. Analogue: a separate VM rather than a container.

## 10. Boot loop guard

The PoC has a known failure mode: if SW registration succeeds but somehow fails to intercept the post-registration reload, `404.html` is served again, sees the image in IDB, registers the runtime again, reloads — indefinitely. Mitigation has two parts.

### 10.1 sessionStorage attempt counter

```js
const ATTEMPT_KEY = `dd:boot:${id}`;
const attempts = parseInt(sessionStorage.getItem(ATTEMPT_KEY) || '0', 10);

if (attempts >= 2) {
  showRecovery(id);  // see §10.3
  return;
}
sessionStorage.setItem(ATTEMPT_KEY, String(attempts + 1));
```

`sessionStorage` is per-tab, per-origin, and clears on tab close. Users always get a fresh attempt in a new tab; users in a stuck tab see the inline recovery UI described in §10.3.

### 10.2 Sentinel probe before reload

After SW activation and before `location.reload()`, fire a synthetic fetch to verify interception is actually happening:

```js
const probe = await fetch(`${scope}__dd/alive`, { cache: 'no-store' });
const alive = probe.headers.get('x-dd-alive') === 'yes';
if (!alive) {
  showRecovery(id);  // see §10.3
  return;
}
location.reload();
```

The runtime handles `/__dd/alive` with a static response carrying the `X-DD-Alive: yes` header. This catches the failure mode *before* the reload, so the loop never starts.

Combine both: counter as the safety net, probe as the diagnostic. The loop becomes structurally impossible.

### 10.3 Inline recovery UI

Because the canonical deployment lives at `dd.gentropic.org` (a distinct origin from `gentropic.org/hyper/`), users in a stuck tab cannot rely on a sibling tool to clean up — `hyper` on the main origin literally cannot see dd's IDB, localStorage, or SW registrations. The bootstrapper must own a minimal recovery surface itself.

When triggered (boot-loop counter exceeded or sentinel probe failed), `404.html` renders an inline error panel offering two actions:

1. **Retry runtime registration.** Unregister any SW for `<scope>`, clear `sessionStorage[ATTEMPT_KEY]`, reload. Image record and per-container storage are preserved. First thing to try.
2. **Delete this container.** Full cleanup using the same helper the image manager's delete action calls (§11): drop the `gcu:img:<id>` marker, delete the IDB record from `images`, prefix-scan and remove `${id}:*` keys from `storage`, unregister the SW for `<scope>`, clear the attempt counter. Image is gone; the user can re-import from a zip if they have one.

The cleanup helper is a shared module imported by both `404.html` and `index.html` so the two recovery paths cannot drift.

For the case where the runtime *is* working but the guest itself is broken (a wedged strict-mode iframe, a buggy trusted-mode app), the image manager at `dd.gentropic.org/` already exposes the same delete action per §11 — no separate page needed.

Broader storage forensics — aggregate views across containers, orphan detection, cross-tool inspection — remain `gentropic/hyper`'s job. Once hyper ships a dd-image build (see §12), users who want forensics install it as a trusted-mode container alongside their other PWAs; v1 just needs the inline per-container reset path here so users can never get permanently stuck even before hyper-as-an-image is available.

## 11. Image manager UI (reference frontend)

Single page, single file (`index.html`). Capabilities:

- **List existing images.** Read `images` store, sort by `createdAt` desc. Show name, isolation badge, created date, short-id, and storage size (sum of file blob sizes).
- **Publish via inline HTML.** Form: name, optional short_name, theme color picker, icon letter, isolation toggle (defaults to strict), HTML textarea (defaults to a generated test page). Synthesizes a manifest, packages the HTML, writes the record, writes the `gcu:img:*` marker, requests `navigator.storage.persist()`, refreshes list. Trusted-mode selection in this path is implicit consent — the user is publishing their own code.
- **Publish via zip upload.** Drop zone and file picker (`accept=".zip"`). Reads the archive, validates per §6.3, computes the content hash id per §6.7, writes the record, writes the `gcu:img:*` marker, refreshes list. On validation failure, shows the structured error inline without writing anything. Helpful early error: if `dd.json` is missing at the root, say so plainly ("this is a zip, but it isn't a dd image"). **Duplicate detection:** if an image with the computed hash already exists in IDB, do not create a second record — surface the existing one in-place with a "this image is already installed as `<name>`" notice.
- **Trusted-mode consent dialog.** Before publishing any image whose manifest declares `"isolation": "trusted"` via the zip-upload path, the manager must show an explicit confirmation dialog naming the image and stating in plain language: *trusted-mode containers have full access to dd's storage on this subdomain — they can inspect, modify, or delete any image or per-container data, including themselves. Only publish trusted images from sources you trust.* The dialog offers Cancel and "Publish in trusted mode." There is no "downgrade to strict instead" option; the image author chose trusted because the image needs trusted (e.g. a `hyper` build that would be useless without host access). Inline-HTML publishing does not show this dialog because the user authored the code themselves; the isolation toggle in that form serves the same role.
- **Open a container.** Link to `<base>/c/<id>/`.
- **Export an image.** Per-image button that re-zips the IDB record per §6.5 and triggers a download.
- **Delete an image.** Implemented as a shared cleanup helper also imported by `404.html`'s recovery panel (§10.3), so the two paths cannot drift.
  - Remove the `gcu:img:<id>` localStorage marker.
  - Remove from `images`.
  - Remove all matching `storage` records (prefix scan on `${id}:`).
  - Unregister the runtime registration for the scope.
  - Clear the `dd:boot:<id>` sessionStorage attempt counter (if present in the current tab).
- **Boot.** On manager page load, write/refresh the `gcu:tool:dd` marker per §8.1.
- **Show overall storage usage** via `navigator.storage.estimate()`.

UI style: follow GCU Switchboard. Canonical tokens, accent semantics (orange=action, teal=info, green=go, amber=caution, red=fault, indigo=selected), typography rules (Barlow for humans, Space Mono for machines), and the light/dark scheme (`:root` = equipment gray, `[data-theme="dark"]` = basalt) live at `gentropic/auditable/ext/switchboard/SPEC.md`. The working `--sw-*` raw-token + `--au-*` semantic-layer block is at `gentropic/auditable/src/style.css` (top ~100 lines). For dd v1, inline the `--sw-*` block and add a `--dd-*` semantic mapping on top — components read only `--dd-*`, never `--sw-*` directly. Single-file deploy ethos rules out depending on a separate stylesheet package; that may change when `github.com/gentropic/switchboard` ships as a standalone single-file CSS package per Switchboard SPEC §9. The PoC's inline Google-blue styling should not survive into dd.

### 11.1 Rendering untrusted image metadata safely

Image manifests come from arbitrary zips and are therefore **untrusted input**. The manager and the `404.html` install-from-shared-link panel (§4.1) both render fields from these manifests — `name`, `shortName`, `themeColor`, `iconText`, file paths in the listing, byte counts, etc.

The manager runs at the host origin with full IDB read/write. An unescaped string injected into the manager DOM is therefore a full-origin XSS that can read or destroy every image and every container's persistent storage. The same is true for the bootstrapper. This is a primary security boundary, not a defense-in-depth nicety.

Rendering discipline:

- All manifest strings (and any other archive-derived strings) are inserted via `textContent` or attribute setters (`element.setAttribute(...)`, `element.style.setProperty(...)`), **never** via `innerHTML`, `outerHTML`, `insertAdjacentHTML`, template-string-into-DOM, or unsanitized attribute injection.
- `themeColor` is a CSS color string and must be validated before being written into a `style` attribute or CSS variable. A simple regex restricting to `#rgb`/`#rrggbb`/`rgb()`/`rgba()`/named colors is sufficient; anything else is rejected at ingestion (§6.3) rather than at rendering.
- File paths from `dd.json.icons[*].src` and from the archive's file list are similarly validated at ingestion (§6.3 path-traversal guard already covers the worst cases) and rendered as plain text.

The manifest validator (§6.3) does not need to lint string content for HTML/JS-like substrings — the rendering layer is the boundary. Validators that try to filter "dangerous-looking" strings end up wrong in both directions (false positives on benign content, false negatives on novel injection vectors). Let strings be arbitrary text; render them as arbitrary text.

## 12. Deployment

The canonical deployment is `dd.gentropic.org` — a dedicated subdomain. Reasons:

- Origin isolation from the rest of gentropic.org. Published containers can't poke at gentropic.org's IDB or service workers.
- Persistent-storage quota lives on the dd subdomain, not the main site.
- `dd.js` at the subdomain root means scopes work without any `Service-Worker-Allowed` header gymnastics.

The existing `gentropic.org/hyper/` storage inspector continues to live on the main origin and — because origins are isolated — cannot see or clean anything on `dd.gentropic.org`. v1 handles the unavoidable per-container recovery cases inline in dd itself (§10.3, §11). For broader storage forensics on the subdomain, the design seam is dd itself: ship a `hyper` build that emits a dd-image zip (trusted-mode, per §9.1), and users install it as a container alongside their other PWAs. No separate `dd.gentropic.org/hyper/` deployment needed — hyper-as-an-image runs at the dd origin with full same-origin access, which is exactly what hyper needs to work. The deferred work is on the hyper side ("produce a dd-compatible build"), not on dd's deployment infrastructure.

GitHub Pages can serve a subdomain via custom-domain configuration with the standard 404.html fallback behavior. Cloudflare Pages, Caddy, or any other static host with custom-404 support also works. Document both paths in the README.

For local dev:

```bash
npx http-server -p 8080
# or any static server that serves 404.html for missing paths
```

## 13. Frontend ecosystem (informative)

dd is a substrate. The image manager is the reference frontend, but the image format (a zip with `dd.json` at root) means any tool can produce dd-compatible images without coupling to a particular dd instance:

- **Holocene** — lifelog views and dashboards exported as dd images. The lifelog platform owns the data; dd hosts the installable view.
- **Auditable Works** — notebook outputs packed as dd images. The notebook becomes an image, the install handle stays on the user's home screen.
- **Patchbay / Vivarium workshop outputs** — student-built tools shipped as dd images without anyone needing to understand SW registration or manifest authoring.
- **`@gcu/build`** — grow a `--target=dd` flag that emits a dd-image zip from a project.
- **A CLI packer** — invoked as `dd` itself, with appropriate flag syntax (`dd if=./image-source/ of=image.zip`). Useful for CI pipelines and matches the namesake.

These are not blocking for v1, but the format must be defined in v1 so they can land cleanly later.

## 14. Honest framing

The README must credit prior art accurately:

- The 404.html → static-host bootstrap is rafgraph's pattern (2016+), originally for SPA routing.
- Dynamic client-side manifests via `data:` URLs or SW responses have well-documented precedent (alshakero, Basset, Progressier).
- SW-virtual-responses-from-IDB is a standard offline-first pattern.
- Multi-scope registration of one SW script is permitted by spec and called out in the Chrome lifecycle docs.

The novel framing — "this is a container runtime for installable PWAs, with a portable zip-based image format" — is the actual contribution. The README leads with that abstraction rather than with the 404 trick.

The factory PoC's "this technique appears to be novel" sentence is incorrect and must not be carried forward.

## 15. Known limitations (v1, to document, not to fix)

- **Trusted-mode containers share IDB.** Documented trade-off for full same-origin power. Users who want isolation pick strict mode.
- **No image update/versioning.** A published image is immutable. Because the id is the content hash of the file tree (§6.7), any edit produces a new id — hence a new install identity. There is no in-place "this is v2 of that image" relationship; old and new versions coexist as separate images. An update flow that lets a user migrate persistent storage from one id to its successor (or attaches a stable "channel" identifier alongside the content hash) is a v2 design question.
- **No quota management.** Images can accumulate without bound until the browser evicts. The manager shows `navigator.storage.estimate()` but does not enforce per-image quotas. Per-container reset and delete are available inline (§10.3, §11) for the cases where users do hit limits.
- **IDB schema is frozen for v1.** The `gentropic-dd` IDB is shared across all containers, and SW updates propagate per-scope and non-atomically (see §7). A schema change in `dd.js` would mean some containers running the old SW temporarily see a schema they don't understand. v1 pins the schema at version 1 and forbids migrations. Schema evolution — per-container schema stamps, a hard cutover ceremony, or a routing layer — is a v2 design problem we now know exists.
- **No image signing.** dd image zips are unauthenticated. Trust is by source (you got it from someone you trust) and inspection (it's a plain zip, you can read it). Sidecar ed25519 signatures (e.g. an `image.zip.sig` companion file) deferred to v2.
- **No streaming decompression.** v1 unpacks images fully into memory before validating. Cap is 50 MB uncompressed; raise in v2 with streaming if needed.

## 16. Non-goals

- Host calls to arbitrary network. The runtime does not proxy `fetch` requests to other origins on behalf of guests. Guests do their own networking under the SW scope rules.
- Inter-container communication. Guests cannot talk to each other through dd. If two containers need to share state, they coordinate through host calls (and the host decides whether to allow it).
- App marketplace, ratings, comments, payments, accounts. dd is a runtime, not a storefront.
- Multi-tenant authentication or per-publisher isolation. dd is single-user / single-origin. Multi-user deployments are not in scope.
- Storage inspection, aggregate views, or cross-tool forensics UI. That's `gentropic/hyper`'s job. dd publishes the GCU markers (§8) so that `hyper` can do its job cleanly. dd does own the minimum recovery surface its own deployment requires — per-container reset and delete reachable from both the bootstrapper (§10.3) and the image manager (§11) — because `gentropic.org/hyper/` cannot reach the dd subdomain's origin. It does not duplicate `hyper`'s broader inspector functionality.

## 17. Deliverables for v1

1. `index.html` — reference image manager UI (dual ingestion, export button, isolation toggle, storage usage display, `gcu:tool:dd` marker write on boot, `gcu:img:*` marker writes on publish/delete, GCU Switchboard styling).
2. `404.html` — bootstrapper with sessionStorage counter, sentinel probe, inline recovery panel (retry / delete) per §10.3, and install-from-shared-link panel per §4.1.
3. `dd.js` — runtime SW with cached DB connection, image-format-aware routing, host-call broker.
4. `shell.html` — strict-mode outer shell with host-call dispatch.
5. Shared in-browser zip pack/unpack helper used by both ingestion and export.
6. Shared in-browser dd-image validator (`dd.json` schema check + zip-safety checks per §6.3).
7. Shared per-container cleanup helper consumed by both `index.html`'s delete action and `404.html`'s recovery panel.
8. Shared canonical content-hash helper (§6.7) consumed by the manager's publish paths and the bootstrapper's install-from-link panel.
9. `examples/hello/` source + `examples/hello.zip` packed — minimal trusted image.
10. `examples/isolated/` source + `examples/isolated.zip` packed — strict image demonstrating `storage` host calls and a persisted counter.
11. `README.md` — accurate prior-art credits, container-runtime framing as the lede, honest novelty claim, ingestion and export documented, recovery story (§10.3 inline + hyper-as-an-image for forensics, per §12) explained.
12. `docs/boot-flow.md`, `docs/image-format.md`, `docs/isolation.md`, `docs/host-calls.md`, `docs/gcu-integration.md` — short focused references.
13. CI: Playwright (or similar) tests that:
    - publish via inline HTML, visit the container URL, verify install criteria
    - publish via zip upload, verify identical resulting record and that the recorded id matches the canonical content hash computed independently from the source files
    - export, re-import on a second profile (different `gentropic-dd` IDB), verify the id is identical — content addressing is deterministic across machines
    - exercise a strict-mode host-call round trip
    - verify `gcu:tool:dd` and `gcu:img:*` markers are written and removed correctly on publish/delete
    - exercise multi-container SW update propagation: publish two containers, ship a modified `dd.js` (e.g. one that returns an extra header from the sentinel route), visit each container in turn, verify both serve the updated runtime — confirms the §7 assumption that the standard SW update flow works across N scope registrations of one script.
    - exercise §4.1 install-from-shared-link: visit `/c/<id>/` for an image not in IDB, drop a matching zip, verify install completes and the container launches; then visit the same URL with a non-matching zip and verify the hash-mismatch error is shown without writing a record.

## 18. License

MIT, aligning with the rest of the GCU stack (including `gentropic/hyper`).
