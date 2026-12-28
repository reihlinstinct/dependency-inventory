# Weekly vulnerability scan (public repos)

Scanned 618 pinned packages from 1923 dependency records against OSV (osv.dev, includes the GitHub Advisory Database).

**17 findings.**

| Severity | Package | Version | ID | CVE | Fixed in | Repos |
|---|---|---|---|---|---|---|
| HIGH (8.1) | `extract-zip` | 2.0.1 | GHSA-7pqw-9j4j-h8q3 | CVE-2026-19693 | - | wa-link-generator |
| HIGH (8.1) | `extract-zip` | 2.0.1 | GHSA-jmr9-qjv8-65gv | CVE-2026-56876 | - | wa-link-generator |
| HIGH (7.5) | `ws` | 8.21.0 | GHSA-37g9-w4hg-h9qr | CVE-2026-140009 | 5.2.8, 6.2.7, 7.5.14, 8.23.0 | archive-mcp, geni-uploader |
| HIGH (7.5) | `ws` | 8.22.1 | GHSA-37g9-w4hg-h9qr | CVE-2026-140009 | 5.2.8, 6.2.7, 7.5.14, 8.23.0 | wa-headless-cli |
| HIGH (7.5) | `zod` | 3.23.8 | GHSA-mrhx-c7xc-m3w5 | CVE-2023-54404 | 4.6.6 | wa-link-generator |
| MEDIUM (6.2) | `semver` | 6.3.1 | GHSA-rfgr-cjwv-66j6 | CVE-2026-137201 | 5.7.3, 6.3.2, 7.8.6 | duty-roster-planner |
| MEDIUM (6.2) | `semver` | 7.8.5 | GHSA-rfgr-cjwv-66j6 | CVE-2026-137201 | 5.7.3, 6.3.2, 7.8.6 | geni-uploader |
| MEDIUM (5.9) | `basic-ftp` | 5.3.1 | GHSA-r4jh-29pc-gfqr | CVE-2026-126346 | 6.2.3 | wa-link-generator |
| MEDIUM (5.5) | `requests` | 2.32.3 | PYSEC-2026-2275 | CVE-2026-25645 | 2.33.0 | shipment-watch |
| MEDIUM (5.3) | `basic-ftp` | 5.3.1 | GHSA-5pm8-86m8-9m6r | CVE-2026-126345 | 6.2.4 | wa-link-generator |
| MEDIUM (5.3) | `requests` | 2.32.3 | GHSA-9hjg-9r4m-mvj7 | CVE-2024-47081 | 2.32.4 | shipment-watch |
| MEDIUM (5.3) | `requests` | 2.32.3 | PYSEC-2026-1872 | CVE-2024-47081 | 2.32.4 | shipment-watch |
| MEDIUM (4.4) | `requests` | 2.32.3 | GHSA-gc5v-m9x4-r6x2 | CVE-2026-25645 | 2.33.0 | shipment-watch |
| UNKNOWN (?) | `Pillow` | 13.0.0 | GHSA-rr9w-vmjp-9cg9 | CVE-2026-137940 | - | municipal-photo-model |
| UNKNOWN (?) | `basic-ftp` | 5.3.1 | GHSA-c475-qrg2-pj4r | CVE-2026-102990 | 6.2.1 | wa-link-generator |
| UNKNOWN (?) | `pillow` | 13.0.0 | GHSA-rr9w-vmjp-9cg9 | CVE-2026-137940 | - | ginot-hair-plans, parking-reporter-app |
| UNKNOWN (?) | `vite` | 6.4.5 | GHSA-p4f5-76q4-ffq7 | CVE-2026-140097 | 6.4.6, 7.3.8, 8.1.7, 8.2.5, 8.3.7 | duty-roster-planner |

## GHSA-7pqw-9j4j-h8q3: extract-zip 2.0.1

extract-zip allows arbitrary file writes through symlink archive entries

- `wa-link-generator` — package-lock.json

## GHSA-jmr9-qjv8-65gv: extract-zip 2.0.1

extract-zip unvalidated symlink path traversal

- `wa-link-generator` — package-lock.json

## GHSA-37g9-w4hg-h9qr: ws 8.21.0

ws: Memory exhaustion DoS via unbounded automatic pong responses

- `archive-mcp` — package-lock.json
- `geni-uploader` — oauth-bootstrap/package-lock.json

## GHSA-37g9-w4hg-h9qr: ws 8.22.1

ws: Memory exhaustion DoS via unbounded automatic pong responses

- `wa-headless-cli` — package-lock.json

## GHSA-mrhx-c7xc-m3w5: zod 3.23.8

Zod can exhaust memory while validating oversized constrained collections

- `wa-link-generator` — package-lock.json

## GHSA-rfgr-cjwv-66j6: semver 6.3.1

node-semver has Regular Expression Denial of Service (ReDoS) in range parsing

- `duty-roster-planner` — package-lock.json

## GHSA-rfgr-cjwv-66j6: semver 7.8.5

node-semver has Regular Expression Denial of Service (ReDoS) in range parsing

- `geni-uploader` — oauth-bootstrap/package-lock.json

## GHSA-r4jh-29pc-gfqr: basic-ftp 5.3.1

basic-ftp: Uncaught exception crashes the Node.js process when a password (or resumed-download path) contains CR/LF

- `wa-link-generator` — package-lock.json

## PYSEC-2026-2275: requests 2.32.3

(no summary)

- `shipment-watch` — requirements.txt

## GHSA-5pm8-86m8-9m6r: basic-ftp 5.3.1

basic-ftp: Uncaught TypeError in MLSD directory-listing parser via __proto__ fact name causes DoS in Client.list()

- `wa-link-generator` — package-lock.json

## GHSA-9hjg-9r4m-mvj7: requests 2.32.3

Requests vulnerable to .netrc credentials leak via malicious URLs

- `shipment-watch` — requirements.txt

## PYSEC-2026-1872: requests 2.32.3

Requests vulnerable to .netrc credentials leak via malicious URLs

- `shipment-watch` — requirements.txt

## GHSA-gc5v-m9x4-r6x2: requests 2.32.3

Requests has Insecure Temp File Reuse in its extract_zipped_paths() utility function

- `shipment-watch` — requirements.txt

## GHSA-rr9w-vmjp-9cg9: Pillow 13.0.0

Pillow: ImageMath integer division and modulo can trigger a hardware exception

- `municipal-photo-model` — requirements-test.txt

## GHSA-c475-qrg2-pj4r: basic-ftp 5.3.1

basic-ftp: Quadratic-time CPU denial of service in Client.list() Unix directory-listing parser (RE_LINE backtracking)

- `wa-link-generator` — package-lock.json

## GHSA-rr9w-vmjp-9cg9: pillow 13.0.0

Pillow: ImageMath integer division and modulo can trigger a hardware exception

- `ginot-hair-plans` — requirements-lock.txt
- `ginot-hair-plans` — requirements-pages.txt
- `parking-reporter-app` — requirements-lock.txt
- `parking-reporter-app` — requirements.txt

## GHSA-p4f5-76q4-ffq7: vite 6.4.5

Vite: Network-exposed development server permits remote code execution

- `duty-roster-planner` — package-lock.json
