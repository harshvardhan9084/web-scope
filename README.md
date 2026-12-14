# Web Scope

**Your device, measured.** Live, local, open-source.

**Live app:** [harshvardhan9084.github.io/web-scope](https://harshvardhan9084.github.io/web-scope) · **Source:** [github.com/harshvardhan9084/web-scope](https://github.com/harshvardhan9084/web-scope)

---

## What is Web Scope?

Web Scope is a friendly instrument panel for your device — a single web page that
measures, in real time, everything your browser can honestly tell you about the
machine it runs on: your screen and GPU, CPU and memory class, battery, cameras and
speakers, codecs and DRM support, network quality, storage quotas, installed fonts,
timezone and locale, and several hundred smaller signals besides.

The idea is simple. Modern browsers are the most instrumented runtime most people
will ever use, yet almost none of that telemetry is visible to the person actually
using the device. Native apps have their "About This Mac" and "Device specs"
screens; the web has scattered `about:` pages and devtools panels. Web Scope puts
all of it on one readable page, in plain language, with the raw API path shown
alongside every value so enthusiasts and developers can trace exactly *how* each
number was obtained.

It is built in the spirit of classic tools like
[mydevice.info](https://mydevice.info) and [deviceinfo.me](https://www.deviceinfo.me/),
but with more depth (376 parameters across 21 categories), a live oscilloscope-style
trace of your display's actual frame timing, two purpose-built views, working
search and filters, and a strict zero-network guarantee. It is aimed at tech
enthusiasts, developers, QA engineers, support desks and the simply curious —
anyone who has ever wanted to answer "what exactly is my browser doing?" without
reading a spec sheet first.

Web Scope is deliberately *not* a scare page. There are no red warnings, no
"fingerprinting exposed!" banners, no lecture about privacy. It presents facts with
neutral status labels and lets you draw your own conclusions. Everything it shows
is information your browser already shares with every site you visit — the only
difference is that here, it is shown **to you instead of about you**.

## What it measures

376 parameters across 21 categories, each with a human-readable name, the raw API
path, the live value, and a short note explaining quirks.

| # | Category | What's inside |
|---|----------|---------------|
| 01 | Browser & Platform | UA string, brands, engine build, languages, plugins, cores, memory |
| 02 | Client Hints (UA-CH) | high-entropy OS version, CPU arch/bitness, device model |
| 03 | Screen & Display | resolution, DPR, color depth, HDR, orientation, refresh rate |
| 04 | Window & Viewport | window geometry, scrollbar width, iframe context, history |
| 05 | Locale, Time & Region | timezone, DST signature, formats, calendars, currencies |
| 06 | Preferences | OS-level UX settings via media queries (reduced motion, data saver…) |
| 07 | Network | connection class, downlink, RTT, local ICE candidates |
| 08 | Storage & Cookies | quota, usage, localStorage/IDB/OPFS, cookie jar visibility |
| 09 | Performance & Timing | navigation timing, JS heap, paint timings, clock precision |
| 10 | GPU — WebGL | unmasked renderer/vendor, limits, precision, 30+ extensions |
| 11 | GPU — WebGPU | adapter identity, features, limits, fallback adapter |
| 12 | Battery | charging state, level, time to full/empty |
| 13 | Media Devices & Codecs | cameras/mics/speakers, H.264→AV1, HDR decode, Widevine/FairPlay |
| 14 | Audio & Speech | sample rate, latency, channel layout, audio DSP signature, TTS voices |
| 15 | Hardware & Sensors | accelerometer, gyro, XR, Bluetooth/USB/Serial/HID, gamepads |
| 16 | Input & Keyboard | pointer/touch capabilities, physical keyboard layout |
| 17 | Fonts & Text | 162-font local sweep, emoji set, text metrics precision |
| 18 | Permissions | live state of 18 permission queries |
| 19 | Security & Auth | secure context, WebCrypto, passkeys, feature policy |
| 20 | Rendering Hashes | canvas / WebGL / audio / math-function probe hashes |
| 21 | Feature Detection | 55+ modern web platform APIs, one flag each |

A curated subset of ~80 of the most interesting values is surfaced in the
**Highlights** view (below), grouped into seven clusters: *Identity & platform,
Display & graphics, Hardware & sensors, Media & codecs, Network & storage,
Signals & integrity,* and *Security & capabilities*.

## The two views

Serving the public means serving many angles at once, so Web Scope ships two
complementary views with one shared search:

- **Highlights** — a curated dashboard: the headline facts in big readable tiles,
  grouped by theme. This is the landing view; most visitors get their answer in
  five seconds without ever scrolling past it.
- **All parameters** — the complete instrument panel: all 376 probes grouped by
  category, with a scroll-spy index rail, per-category progress bars, and full
  detail cards.

Both views share the sticky control bar: free-text search, status chips
(all / read / empty / absent / error) and a category selector. Searching in
Highlights automatically widens to All parameters — and returns you to where you
were when you clear it. Any tile in Highlights or on the hero readout is a button:
click it to jump to the full card behind that value, which expands and flashes.

**Search** matches human-readable names, raw API paths, category names, notes and
the resolved values themselves (so `1080`, `vulkan`, `passkey` or `2500 ms` all
find the right cards). Multiple words are combined with AND. Press <kbd>/</kbd>
to focus, <kbd>Esc</kbd> to clear.

## The live trace

The small panel in the hero is a real oscilloscope, not a decoration. It renders
your display's actual frame cadence, sampled from `requestAnimationFrame` deltas —
the jagged spike you see at load is genuine frame jitter while the 376 probes
execute. During a scan a sweep line crosses the panel; when measurement settles,
the sweep stops and the trace keeps streaming your refresh timing live. On a
stable 60 Hz display it settles into a near-flat line; on a busy or throttled
machine you will see it. The measured refresh rate is printed in the corner.

## Privacy by construction

- **Zero network requests.** No analytics, no font CDN, no IP lookup, no STUN
  servers. The WebRTC probe gathers local candidates only (`iceServers: []`).
  Open DevTools → Network and watch it stay empty after load.
- **No cookies, no accounts, no storage of your data.** The only persisted items
  are your theme and view preferences (`ws-theme`, `ws-view` in localStorage —
  and clearing site data removes them).
- **Export is yours alone.** "Copy JSON" and "Export" generate
  `webscope-report.json` locally in your browser. Nothing is uploaded anywhere,
  by design.
- The page never calls an API that prompts for permission (camera, mic,
  notifications, local fonts). It only reads what browsers disclose freely.

## Status labels

Every card carries one of four neutral badges:

| Badge | Meaning |
|-------|---------|
| `READ` | the value was retrieved successfully |
| `EMPTY` | the API answered but withheld content (empty string / array) |
| `ABSENT` | the API does not exist in this browser |
| `ERROR` | the call refused or threw (e.g. permission denied) |

Anti-fingerprinting browsers (Firefox with ResistFingerprinting, Brave, Tor,
tracking protection modes) will legitimately show more `EMPTY` / `ABSENT` /
randomized results. That is the feature working as intended, not a bug — the notes
on individual cards call out where this is expected.

## Run it

No build step, no dependencies, no server requirement. Pick one:

```bash
# 1. Just open the file
xdg-open index.html            # or double-click it

# 2. Or serve it (nicer URLs, needed for some APIs on localhost)
python3 -m http.server 8000    # → http://localhost:8000

# 3. Or use the deployed copy
#    https://harshvardhan9084.github.io/web-scope
```

## Deploy your own copy on GitHub Pages

1. Create a repository (this project lives at `harshvardhan9084/web-scope`; a fork
   works identically).
2. Copy `index.html` (and this README) into the repository root.
3. **Settings → Pages → Build and deployment → Deploy from a branch**, pick your
   default branch and `/ (root)`, save.
4. Your copy is live at `https://<username>.github.io/web-scope/` in about a minute.

### Custom domain (optional)

- Add a `CNAME` file (no extension, containing only your domain) to the repo root.
- Point DNS: a `CNAME` record `www → <username>.github.io`, or `A` records for the
  apex: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
- Tick **Enforce HTTPS** in Pages settings (required for HSTS-preloaded TLDs
  like `.app`).

## About the code

The entire product is **one file** — `index.html`, roughly 1,700 lines, zero
dependencies. It is written to be read. The structure, in order:

1. **Design tokens & CSS** — a small custom-property system (dark and light
   palettes, hairline borders, monospace data type). No frameworks, no webfonts;
   the UI is built from system `system-ui` for prose and `ui-monospace` for data.
2. **HTML shell** — semantic and static: top bar, hero with the trace canvas,
   readout strip, stats strip, live strip, sticky control bar, and two view
   containers whose contents are generated at runtime.
3. **Probe registry** — 269 declarative `R(category, name, path, fn, note)`
   entries; loops expand these into the 376 probes (e.g. every WebGL limit, every
   media query, every feature flag). Async, slow or expensive probes are memoized
   promises created once at startup (UA-CH, battery, device list, fonts sweep,
   audio render, refresh-rate sampling, local ICE gathering — all with timeouts,
   all failures captured and counted, none able to break the page).
4. **Engine & UI** — the resolver loop (`run` → status classification →
   `paint`), the live counters, the two views, scroll-spy, filters, JSON
   snapshot/export, theme handling, and the frame-timing trace.

### Adding a probe

One line, anywhere in the registry section:

```js
R('screen', 'Dynamic range', "matchMedia('(dynamic-range: hdr)')", () => {
  const r = matchMedia('(dynamic-range: hdr)');
  return r === undefined ? undefined : (r.matches ? 'HDR' : 'SDR');
}, 'whether the display supports HDR output');
```

- `fn` may return a value, a promise, `undefined` (→ `ABSENT`), an empty
  string/array (→ `EMPTY`), or throw (→ `ERROR`). Everything is captured.
- To surface it in Highlights, add `{ n: '<name>' }` (or `{ names: [...],
  suffix, trim }`) to the relevant cluster in `CLUSTERS`.
- The search index, status counts, per-category progress bars and JSON export
  pick it up automatically.

### Browser support

Built and tested on Chromium ≥ 120 and Firefox; Safari works with graceful
`ABSENT` degradation (Chromium-only layers such as UA-CH, WebGPU, battery and
`deviceMemory` are classified automatically rather than breaking anything).
No Internet Explorer.

## FAQ

**Is anything sent to a server?** No. The page is a static file; after the HTML
loads, no further network traffic exists. Verify in the Network tab.

**Why is my GPU name shown as "ANGLE (Google, Vulkan…)"?** That is the real,
unmasked renderer string Chrome reports for your GPU/driver stack via
`WEBGL_debug_renderer_info` — SwiftShader means Chrome fell back to software
rendering.

**Why do some values differ between visits or browsers?** Some browsers
deliberately add noise or unify values (see *Status labels* above); some values
 legitimately change (battery level, heap, network). The notes on each card
explain the mechanism where it matters.

**Can I use this as a support/debug widget?** Yes — hit **Export** and share the
generated `webscope-report.json`. It contains the same data you see, in a stable
schema (`tool`, `stats`, `results[{category,name,path,status,value,note}]`).

**Why "Web Scope"?** Because it behaves like a measurement instrument: it does not
judge, it does not transmit — it shows you the waveform.

## License

MIT — see [LICENSE](LICENSE).

## Credits

Inspired by the classics — [mydevice.info](https://mydevice.info),
[Device_Info](https://www.deviceinfo.me/), Coveryourtracks — and by every "what is
my screen resolution" page that ever saved a support ticket. All probing code here
is original, dependency-free, and meant to be read.
