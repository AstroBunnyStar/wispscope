# WispScope

WispScope is a static, browser-side latency checker for public [Wisp](https://github.com/MercuryWorkshop/wisp-protocol) relays. It opens real Wisp WebSockets, asks each relay to connect to `google.com:80`, sends an HTTP request, and measures the first response byte.

This is a testing tool, not a proxy. The page itself has no backend and does not route your browsing traffic.

## Live demo

[Open the WispScope scanner](https://astrobunnystar.github.io/wispscope/) — it runs entirely in your browser.

## Current data

The generated scanner contains **401 relay URLs**:

- **57 independent endpoints** in `wisp-relays/independent-57.txt`
- **344 aliases** in `wisp-relays/scanner-relays-454.json`
- **1,003 verified URLs** including the wider alias pool in `wisp-relays/verified-total.txt`
- **53 of the 57** independent endpoints also pass the Eaglercraft check (launcher Origin + Minecraft 25565) in `wisp-relays/eagler-compat.json`

Aliases are working hostnames that share a known backend or operator with another entry. They are useful as fallbacks, but they do not add independent redundancy. The discovery notes and verification results are in [`wisp-relays/README-new-relays.md`](wisp-relays/README-new-relays.md).

## Using the scanner

Open `wisp-scanner/index.html` directly, or serve the folder:

```sh
cd wisp-scanner
python -m http.server 8000
```

Then visit `http://localhost:8000/` and choose **Scan all** or **Independent**. Some relays reject requests from a foreign browser `Origin` even though they work from Node or a native Wisp client. A browser failure is therefore not always proof that a relay is dead; it can be an Origin/CORS policy.

The Node verifier is the stricter check used for the published results:

```sh
TIMEOUT=8000 CONCURRENCY=8 \
  node wisp-relays/verify-generic.mjs input.json results.json

MC_INPUT=results.json MC_OUTPUT=mc.json \
  MC_TIMEOUT=12000 MC_CONCURRENCY=4 \
  node wisp-relays/mc-test-expanded.mjs
```

An endpoint is added only after it completes the Wisp handshake, returns an actual HTTP response through `CONNECT google.com:80`, and passes a Minecraft Java status ping on port 25565.

### Eaglercraft compatibility

The launcher needs a different check than the table above: it connects from `https://astrobunnystar.github.io` and tunnels to a Minecraft server, not to `google.com:80`. Some relays accept the Wisp handshake with no `Origin` but reject the launcher's:

```sh
node wisp-relays/eagler-compat.mjs
```

It sends the Wisp handshake with `Origin: https://astrobunnystar.github.io`, then `CONNECT <minecraft-host>:25565`, and requires a parsed Minecraft status response. Every relay is classified:

- `ok` — Minecraft status received through the relay
- `mc-blocked` — Wisp works, but the Minecraft connect is refused on every target
- `origin-blocked` — upgrade refused with that Origin, accepted without it
- `wisp-fail` — upgrade accepted, Wisp handshake never completed
- `dead` — refused without the Origin too

Output goes to `wisp-relays/eagler-compat.json`, `eagler-compat-working.txt` and `eagler-compat-summary.json`. The **Use with Eaglercraft** panel in the scanner lists only `ok` relays — a relay that passes `google.com:80` but refuses Minecraft is not offered — and its **Copy** button copies the complete `play.html?wisp=…` launch link.

The relay table carries the same verdict per row, so a relay can never look launcher-ready in one place and blocked in another: `MC` for `ok`, `NO MC` for `mc-blocked`, `MC ?` when the Eaglercraft check produced no Minecraft result, and a `not in launcher · reason` line under the URL of every relay the dropdown leaves out.

After each verification run, re-apply the evidence so the dataset and the generated scanner cannot drift apart:

```sh
node wisp-relays/apply-eagler-compat.mjs
```

It rewrites the `eagler` field on independent entries from `eagler-compat.json`, removes the field from any relay without current evidence (so a relay cannot stay on offer on stale data), and regenerates `wisp-scanner/index.html` from the template. A second run prints `changed: none` and writes nothing, so the command doubles as the staleness check. Relays the evidence does not cover appear in the panel as "not yet tested".

## Adding these relays to GUST

GUST is a single-file web proxy from Nautilus Labs:

- Source repository and app: <https://github.com/nautilus-os/GUST> (`index.html`)
- GUST's README says to use `index.html` from the repository, not the older SVG links.

The current GUST has two transports and one shared pool:

- **WISP** — WebSocket relays with `wss://` URLs. Every relay in this scanner is a WISP relay.
- **Bare v3** — plain HTTPS servers with `https://` URLs and no WebSocket. GUST marks this transport as experimental. You can turn it on in Hybrid mode (WISP + Bare v3 together) or Bare-only mode (strict, no `wss://`).
- **Smart Pool** — an adaptive scheduler that picks the fastest server in the pool by live transfer rate and latency. It also lowers its concurrency limit and backs off when a server returns `429`.

WISP relays from WispScope belong in GUST's WISP fields and in the WISP part of its pool list. They are not Bare v3 servers, so do not put them in the Bare fields.

The scanner has a **Use with GUST** panel. It gives one relay for **WISP Server URL**, one for **Fallback WISP Server**, and a copy-ready `.txt` list of all independent relays (one `wss://` URL per line) that GUST's list importer accepts.

### Use the Settings UI

All settings are in **Settings**. Values are stored in `localStorage` for the origin where you load GUST.

1. Open GUST (`index.html`) and open **Settings**.
2. Select **Connection** on the left.
3. Under **WISP Server URL**, paste a `wss://…` relay from the scanner or from `wisp-relays/independent-57.txt`. Click the checkmark to save and apply it. This is stored in `gust:wisp:v1`. The Reset button returns to the built-in default `wss://wisp.freewisp.org/` (the `DEFAULT_WISP` value in the source).
4. Optional: in **Custom WISP Links**, type a label and a URL, then click **Add & Use**. GUST stores your list in `gust:wisp:customlinks:v1` as a JSON array of `{name, url}` objects. It also makes that link the active server in `gust:wisp:v1`. The input accepts a full `wss://…` URL or a bare domain; GUST adds `wss://` and `/wisp/` when they are missing.
5. To use many relays, stay on **Connection** and scroll to **Server Pool & List (WISP + Bare)**.
   - Turn on **Enable Smart Pool** (`gust:wisp:poolmode:v1`). Without it, GUST uses the single active WISP server.
   - In **Import Server List (WISP / Bare)**, click **Upload File** or drop a file on the box. GUST accepts `.csv`, `.json`, `.md`, and `.txt` files and imports WISP and Bare v3 sections from the same file. For the scanner list, use the `.txt` format: one `wss://` URL per line. GUST puts those URLs in the WISP pool and saves them in `gust:wisp:imported:v1`. `https://` URLs in a file go to the Bare pool (`gust:bare:imported:v1`).
   - The **Only import UP servers (skip DOWN)** box is on by default. A plain URL list has no status column, so each line counts as UP.
   - Use the **All / WISP / BARE** buttons to filter the pool. Click a row to switch to that server, or use **Use Fastest** to pick the best one.
6. Optional: select **Fallback** on the left. Turn on **Enable fallback on load error** (`gust:fallback:enabled`, stored as `'0'` when off) and put a second, independent relay in **Fallback WISP Server** (`gust:fallback:wisp`). The built-in fallback is `wss://mages.io/wisp/`. The retry controls below it set `gust:fallback:retries`, `gust:fallback:delay`, `gust:fallback:5xx`, `gust:fallback:timeout`, and `gust:fallback:dns`.
7. For redundancy, pick independent relays from different operators. Do not pair a relay with an alias of the same backend.

### Bare v3 and Hybrid mode

In **Settings → Connection**, the BARE v3 area has these controls:

- **Enable Bare v3 (Hybrid WISP + Bare)** — `gust:bare:enabled:v1`. Runs `https://` Bare v3 servers next to `wss://` WISP relays.
- **Bare-only mode (strict — no wss://)** — `gust:bare:only:v1`. Blocks WISP and uses only Bare v3 servers.
- **Bare Server URL (v3)** — `gust:bare:url:v1`. Put an `https://…/bare/` URL here. The built-in presets in the source are `https://definitelyscience.com/bare/`, `https://mages.io/bare/`, and `https://lichology.com/bare/`.
- **Custom Bare v3 Links** — `gust:bare:customlinks:v1`. Works like Custom WISP Links: label, URL, **Add & Use**.

WispScope only tests WISP relays. It does not test Bare v3 servers, so it does not supply any `https://…/bare/` URLs.

### Change the hard-coded default (fork)

1. Fork `nautilus-os/GUST`.
2. In `index.html`, change `DEFAULT_WISP` from `wss://wisp.freewisp.org/` to your relay. The Reset button uses this value.
3. If you want another fallback, change `DEFAULT_FALLBACK_WISP` (currently `wss://mages.io/wisp/`).
4. To change the built-in pool or Bare presets, edit `WISP_POOL_DEFAULTS`, `BARE_PRESETS`, and `DEFAULT_BARE`.
5. GUST's README says `index.html` is the current app and the SVG build is older. If you use the SVG build, make the same changes in its files.
6. Commit your fork and open its `index.html`. Serve it from a static host if you want a link you can share.

## Adding or updating a relay here

1. Add candidates to a JSON file as `{ "url": "wss://…" }`.
2. Run `verify-generic.mjs`.
3. Run `mc-test-expanded.mjs` on the HTTP survivors.
4. Check that the hostname is not an alias of an existing backend.
5. Add the result to `wisp-relays/scanner-relays-454.json`, then regenerate `wisp-scanner/index.html` by replacing the `__RELAY_DATA__` placeholder in `wisp-scanner/scanner.template.html` with the updated JSON.
6. Update the visible counts and the independent/verified text files.

## Safety

A Wisp relay can see the destinations you connect to and can serve or alter unencrypted traffic. Use HTTPS destinations, avoid signing into sensitive accounts through an unfamiliar public relay, and prefer relays you trust or self-host. The fact that an endpoint passes the latency test does not make it trustworthy.
