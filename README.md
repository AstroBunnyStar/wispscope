# wispscope

a static, browser-side latency checker for public [Wisp](https://github.com/MercuryWorkshop/wisp-protocol) relays. it opens real Wisp websockets, asks each relay to connect to `google.com:80`, sends an http request and times the first byte back.

it's a testing tool, not a proxy. the page has no backend and doesn't route your browsing traffic.

live scanner: <https://astrobunnystar.github.io/wispscope/>

## what's in the data right now

the generated scanner has **401 relay urls**:

- **57 independent endpoints** in `wisp-relays/independent-57.txt`
- **344 aliases** in `wisp-relays/scanner-relays-454.json`
- **1,003 verified urls** with the wider alias pool in `wisp-relays/verified-total.txt`
- **53 of the 57** independent endpoints also pass the eaglercraft check (launcher origin + minecraft 25565) in `wisp-relays/eagler-compat.json`

aliases are working hostnames that share a backend or operator with another entry. they're handy as fallbacks, but they don't add independent redundancy. discovery notes and verification results live in [`wisp-relays/README-new-relays.md`](wisp-relays/README-new-relays.md).

## using the scanner

open `wisp-scanner/index.html` directly, or serve the folder:

```sh
cd wisp-scanner
python -m http.server 8000
```

then go to `http://localhost:8000/` and hit **Scan all** or **Independent**. some relays reject requests from a foreign browser `Origin` even when they work from node or a native Wisp client. a browser failure isn't always proof a relay is dead. sometimes it's just origin or CORS policy.

the node verifier is the stricter check, and it's what the published results use:

```sh
TIMEOUT=8000 CONCURRENCY=8 \
  node wisp-relays/verify-generic.mjs input.json results.json

MC_INPUT=results.json MC_OUTPUT=mc.json \
  MC_TIMEOUT=12000 MC_CONCURRENCY=4 \
  node wisp-relays/mc-test-expanded.mjs
```

a relay only gets added after it does the Wisp handshake, returns a real http response through `CONNECT google.com:80`, and passes a minecraft java status ping on port 25565.

### eaglercraft compatibility

the launcher needs a different check than the table above. it connects from `https://astrobunnystar.github.io` and tunnels to a minecraft server, not to `google.com:80`. some relays accept the Wisp handshake with no origin but reject the launcher's:

```sh
node wisp-relays/eagler-compat.mjs
```

it sends the Wisp handshake with `Origin: https://astrobunnystar.github.io`, then `CONNECT <minecraft-host>:25565`, and needs a parsed minecraft status response. each relay gets a label:

- `ok`: minecraft status came back through the relay
- `mc-blocked`: Wisp works, but the minecraft connect is refused on every target
- `origin-blocked`: upgrade refused with that origin, accepted without it
- `wisp-fail`: upgrade accepted, handshake never finished
- `dead`: refused without the origin too

output goes to `wisp-relays/eagler-compat.json`, `eagler-compat-working.txt` and `eagler-compat-summary.json`. the **Use with Eaglercraft** panel in the scanner lists only `ok` relays, so a relay that passes `google.com:80` but refuses minecraft doesn't get offered. its **Copy** button copies the full `play.html?wisp=...` launch link.

the relay table carries the same verdict on each row: `MC` for `ok`, `NO MC` for `mc-blocked`, `MC ?` when the eaglercraft check had no minecraft result, and a `not in launcher · reason` line under the url of every relay the dropdown leaves out.

after each verification run, put the evidence back into the data so the dataset and generated scanner can't drift:

```sh
node wisp-relays/apply-eagler-compat.mjs
```

it rewrites the `eagler` field on independent entries from `eagler-compat.json`, removes the field from relays without current evidence, and regenerates `wisp-scanner/index.html` from the template. a second run prints `changed: none` and writes nothing, so it doubles as a staleness check. relays without evidence show as "not yet tested" in the panel.

## using these relays in GUST

GUST is a single-file web proxy from Nautilus Labs: <https://github.com/nautilus-os/GUST> (`index.html`). its readme says to use `index.html` from the repo, not the older svg links.

current GUST has two transports and one shared pool:

- **WISP**: websocket relays with `wss://` urls. every relay in this scanner is a WISP relay.
- **Bare v3**: plain `https://` servers with no websocket. GUST marks this experimental. you can run it with WISP in Hybrid mode, or Bare-only.
- **Smart Pool**: a scheduler that picks the fastest server by live transfer rate and latency. it lowers its concurrency limit and backs off when a server returns `429`.

WispScope relays go in GUST's WISP fields and the WISP part of its pool list. they are not Bare v3 servers, so keep them out of the Bare fields.

the scanner has a **Use with GUST** panel. it gives you one relay for **WISP Server URL**, one for **Fallback WISP Server**, and a copy-ready `.txt` list of every independent relay (one `wss://` url per line) that GUST's list importer takes.

### settings ui

all settings are under **Settings**. values go in `localStorage` for the origin where you load GUST.

1. open GUST (`index.html`), then **Settings**, then **Connection**.
2. under **WISP Server URL**, paste a `wss://...` relay from the scanner or from `wisp-relays/independent-57.txt`. click the checkmark to save and apply. it's stored in `gust:wisp:v1`. Reset goes back to the built-in default `wss://wisp.freewisp.org/` (the `DEFAULT_WISP` value in the source).
3. optional: in **Custom WISP Links**, type a label and url, then **Add & Use**. GUST stores the list in `gust:wisp:customlinks:v1` as a json array of `{name, url}` and makes it the active server in `gust:wisp:v1`. a bare domain gets `wss://` and `/wisp/` added.
4. to use many relays, stay on **Connection** and scroll to **Server Pool & List (WISP + Bare)**.
   - turn on **Enable Smart Pool** (`gust:wisp:poolmode:v1`). without it GUST uses just the active WISP server.
   - in **Import Server List (WISP / Bare)**, click **Upload File** or drop a file on the box. GUST takes `.csv`, `.json`, `.md` and `.txt` and reads WISP and Bare v3 sections from the same file. for the scanner list use `.txt`: one `wss://` url per line. GUST puts those in the WISP pool and saves them in `gust:wisp:imported:v1`. `https://` urls go to the Bare pool (`gust:bare:imported:v1`).
   - **Only import UP servers (skip DOWN)** is on by default. a plain url list has no status column, so every line counts as UP.
   - use the **All / WISP / BARE** buttons to filter. click a row to switch to it, or **Use Fastest** to let it pick.
5. optional: open **Fallback**, turn on **Enable fallback on load error** (`gust:fallback:enabled`, stored as `'0'` when off) and put a second, independent relay in **Fallback WISP Server** (`gust:fallback:wisp`). the built-in fallback is `wss://mages.io/wisp/`. retry controls below set `gust:fallback:retries`, `gust:fallback:delay`, `gust:fallback:5xx`, `gust:fallback:timeout` and `gust:fallback:dns`.
6. for real redundancy, pick relays from different operators. don't pair a relay with an alias of the same backend.

### bare v3 and hybrid mode

in **Settings > Connection**, the BARE v3 area has:

- **Enable Bare v3 (Hybrid WISP + Bare)**: `gust:bare:enabled:v1`. runs `https://` Bare v3 servers next to `wss://` WISP relays.
- **Bare-only mode (strict, no wss://)**: `gust:bare:only:v1`. blocks WISP and uses Bare v3 only.
- **Bare Server URL (v3)**: `gust:bare:url:v1`. built-in presets in the source are `https://definitelyscience.com/bare/`, `https://mages.io/bare/` and `https://lichology.com/bare/`.
- **Custom Bare v3 Links**: `gust:bare:customlinks:v1`, same idea as custom WISP links.

WispScope only tests WISP relays. it doesn't test Bare v3 servers, so it supplies no `https://.../bare/` urls.

### changing the hard-coded default in your own fork

1. fork `nautilus-os/GUST`.
2. in `index.html`, change `DEFAULT_WISP` from `wss://wisp.freewisp.org/` to your relay. Reset uses this value.
3. for another fallback, change `DEFAULT_FALLBACK_WISP` (currently `wss://mages.io/wisp/`).
4. to change the built-in pool or Bare presets, edit `WISP_POOL_DEFAULTS`, `BARE_PRESETS` and `DEFAULT_BARE`.
5. GUST's readme says `index.html` is the current app and the svg build is older. if you use the svg build, make the same changes there.
6. commit your fork and open its `index.html`, or serve it from a static host for a link you can share.

## adding or updating a relay here

1. add candidates to a json file as `{ "url": "wss://..." }`.
2. run `verify-generic.mjs`.
3. run `mc-test-expanded.mjs` on the http survivors.
4. check that the hostname isn't an alias of an existing backend.
5. add the result to `wisp-relays/scanner-relays-454.json`, then regenerate `wisp-scanner/index.html` by replacing the `__RELAY_DATA__` placeholder in `wisp-scanner/scanner.template.html` with the updated json.
6. update the visible counts and the independent/verified text files.

## safety

a Wisp relay can see the places you connect to and can serve or change unencrypted traffic. use https destinations, don't sign into sensitive accounts through an unfamiliar public relay, and prefer relays you trust or host yourself. passing a latency test doesn't make a relay trustworthy.

## credits

made by Lunamix_ (AstroBunnyStar). the [Wisp protocol](https://github.com/MercuryWorkshop/wisp-protocol) is by MercuryWorkshop. GUST is by [Nautilus Labs](https://github.com/nautilus-os).
