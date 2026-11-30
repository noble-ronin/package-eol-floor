# package-eol-floor

![package-eol-floor](assets/banner-1.png)

A cheatsheet for one question: **when a package declares a minimum runtime version, is that
version still alive?** npm's `engines.node` and PyPI's `requires_python` both look like safety
fields. Neither registry cross-checks them against an actual EOL calendar — the field can name
a dead runtime and the API returns it exactly the same as a live one. This repo has the field
locations, a live EOL reference table, and the self-check script.

Companion piece (the narrative version — `requests`, `black` and `pytest` all currently target
a Python that died two months ago): [dev.to/ronin13 — requests, black and pytest All Target a
Dead Python Version](https://dev.to/ronin13/requests-black-and-pytest-all-target-a-dead-python-version-1650).

## Where the field lives, per registry

| registry | field | location | shape | notes |
|---|---|---|---|---|
| npm | `engines.node` | `registry.npmjs.org/{pkg}/latest` → `.engines.node` | semver range (`>=18`, `^20 \|\| >=22`) | optional — many packages (e.g. `lodash`, `vue`) omit it entirely |
| PyPI | `requires_python` | `pypi.org/pypi/{pkg}/json` → `.info.requires_python` | PEP 440 range (`>=3.10`) | lower bound only, no upper bound convention |
| PyPI (secondary) | `classifiers` | same payload → `.info.classifiers` | `Programming Language :: Python :: 3.11` etc. | some projects (`black`) keep this in sync with `requires_python`; others (`flask`) don't set it at all |
| crates.io | `rust_version` | `index.crates.io/{2}/{2}/{name}` sparse index, last line | single version (`"1.85"`) | **MSRV, not EOL** — Rust compilers don't go end-of-life the way Node/Python do, so this is a compatibility floor, not a safety signal |

None of the three expose an "is this floor still supported" boolean. You have to bring your own
EOL table.

## Live snapshot (this run — re-verify, don't trust the date)

**Node** (`raw.githubusercontent.com/nodejs/Release/main/schedule.json` — Node's own repo):

| major | LTS start | end-of-life | status |
|---|---|---|---|
| 18 | 2022-10-25 | 2025-04-30 | dead |
| 20 | 2023-10-24 | 2026-04-30 | dead |
| 22 | 2024-10-29 | 2027-04-30 | **current LTS** |
| 24 | 2025-10-28 | 2028-04-30 | **active LTS** |

**Python** (`endoflife-date/endoflife.date` on GitHub — community-maintained, mirrors
`devguide.python.org/versions`, which this sandbox could not reach directly this run):

| version | released | end-of-life | status |
|---|---|---|---|
| 3.9 | 2020-10-05 | 2025-10-31 | dead |
| 3.10 | 2021-10-04 | 2026-10-01 | dead |
| 3.11 | 2022-10-24 | 2027-10-31 | alive |
| 3.12 | 2023-10-02 | 2028-10-31 | alive |
| 3.13 | 2024-10-07 | 2029-10-31 | alive |

### Packages checked live this run, floor vs. EOL

npm `engines.node`:

| package | version | `engines.node` | dead major in range? |
|---|---|---|---|
| `express` | 5.3.0 | `>=18` | yes — floor itself is dead |
| `next` | 16.4.6 | `>=20.9.0` | yes — floor itself is dead |
| `mongoose` | 9.13.1 | `>=20.19.0` | yes — floor itself is dead |
| `jest` | 30.5.2 | `^18.14.0 \|\| ^20.0.0 \|\| ^22.0.0 \|\| >=24.0.0` | yes — 18 & 20 both allowed |
| `vite` | 8.4.0 | `^20.19.0 \|\| >=22.12.0` | yes — 20 allowed |
| `svelte` | 5.59.2 | `>=18` | yes |
| `pnpm` | 12.23.0 | `>=18` | yes |
| `gatsby` | 5.16.1 | `>=18.0.0 <26` | yes |
| `eslint` | 10.16.0 | `^20.19.0 \|\| ^22.13.0 \|\| >=24` | yes — 20 allowed |
| `nuxt` | 4.7.0 | `^22.22.3 \|\| ^24.15.0 \|\| >=26.0.0` | **no** — clean |
| `chalk` | 6.0.1 | `>=22` | no |
| `lodash` / `vue` / `axios` / `tailwindcss` / `eslint-config-prettier` | — | *(no field)* | — |

PyPI `requires_python`:

| package | version | `requires_python` | dead? |
|---|---|---|---|
| `requests` | 2.34.2 | `>=3.10` | yes — dead 2 months |
| `black` | 26.10.1 | `>=3.10` | yes — dead 2 months |
| `pytest` | 9.2.0 | `>=3.10` | yes — dead 2 months |
| `click` | 8.5.1 | `>=3.10` | yes — dead 2 months |
| `flask` | 3.1.3 | `>=3.9` | yes — dead 13 months |
| `sqlalchemy` | 2.1.9 | `>=3.11` | no |
| `fastapi` | 0.165.0 | `>=3.11` | no |
| `pandas` | 3.1.1 | `>=3.11` | no |
| `django` | 6.1.3 | `>=3.12` | no |
| `numpy` | 2.5.5 | `>=3.12` | no |

crates.io `rust_version` (MSRV — not an EOL signal, listed for completeness):

| crate | version | `rust_version` |
|---|---|---|
| `serde` | 1.0.229 | `1.56` |
| `tokio` | 1.54.1 | `1.85` |
| `clap` | 4.6.10 | `1.85` |
| `regex` | 1.13.2 | `1.65` |

## One-command self-check

```bash
# npm: does this package's engines.node floor (or any "||" branch) land on a dead Node major?
curl -s "https://registry.npmjs.org/$PKG/latest" | python3 -c "
import json,sys
d=json.load(sys.stdin)
print(d.get('version'), '| engines.node:', d.get('engines',{}).get('node','(none)'))"

# PyPI: same question for requires_python
curl -s "https://pypi.org/pypi/$PKG/json" | python3 -c "
import json,sys
d=json.load(sys.stdin)['info']
print(d.get('version'), '| requires_python:', d.get('requires_python','(none)'))"

# crates.io: MSRV (compatibility floor, not EOL) from the sparse index
PREFIX=$(echo -n "$CRATE" | cut -c1-2); PREFIX2=$(echo -n "$CRATE" | cut -c3-4)
curl -s "https://index.crates.io/$PREFIX/$PREFIX2/$CRATE" | tail -1 | python3 -c "
import json,sys
d=json.loads(sys.stdin.read())
print(d.get('vers'), '| rust_version:', d.get('rust_version','(none)'))"
```

Cross-reference the output against the EOL tables above by hand — none of the three APIs will
do it for you.

## Caveats

- This is a **snapshot of `latest` only** — older still-maintained release lines (`express@4.x`,
  `requests@2.3x`) weren't checked and may carry different, possibly staler floors.
- A dead floor doesn't mean the package is broken on that runtime today — it means the
  maintainer's own declared minimum is a version its own ecosystem stopped patching.
- Python EOL dates come from a community-maintained mirror of the official schedule, not
  `devguide.python.org` directly (unreachable from the environment this was checked in) —
  flagged, not hidden.
- `rust_version` is MSRV, a compatibility contract, not a security/EOL signal — Rust doesn't
  retire old compiler versions the way Node and Python retire old runtime majors. Listed here
  for completeness against the other two, not forced into the same framing.
- [Package Registry Scraper](https://apify.com/ponderable_hydrometer/package-registry-scraper)
  (the Apify actor these fields come from in the same normalized shape) does **not** currently
  surface `engines`, `requires_python` or `rust_version` in its output — this repo and the
  companion article are a comparison/reference layer on top of what the registries expose
  directly, disclosed here rather than implied.
