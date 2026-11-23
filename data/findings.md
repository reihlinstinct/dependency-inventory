# Weekly vulnerability scan (public repos)

Scanned 418 pinned packages from 1380 dependency records against OSV (osv.dev, includes the GitHub Advisory Database).

**6 findings.**

| Severity | Package | Version | ID | CVE | Fixed in | Repos |
|---|---|---|---|---|---|---|
| HIGH (8.1) | `extract-zip` | 2.0.1 | GHSA-7pqw-9j4j-h8q3 | CVE-2026-19693 | - | wa-link-generator |
| HIGH (8.1) | `extract-zip` | 2.0.1 | GHSA-jmr9-qjv8-65gv | CVE-2026-56876 | - | wa-link-generator |
| HIGH (7.5) | `zod` | 3.23.8 | GHSA-mrhx-c7xc-m3w5 | CVE-2023-54404 | 4.6.6 | wa-link-generator |
| MEDIUM (5.9) | `basic-ftp` | 5.3.1 | GHSA-r4jh-29pc-gfqr | CVE-2026-126346 | 6.2.3 | wa-link-generator |
| MEDIUM (5.3) | `basic-ftp` | 5.3.1 | GHSA-5pm8-86m8-9m6r | CVE-2026-126345 | 6.2.4 | wa-link-generator |
| UNKNOWN (?) | `basic-ftp` | 5.3.1 | GHSA-c475-qrg2-pj4r | CVE-2026-102990 | 6.2.1 | wa-link-generator |

## GHSA-7pqw-9j4j-h8q3: extract-zip 2.0.1

extract-zip allows arbitrary file writes through symlink archive entries

- `wa-link-generator` — package-lock.json

## GHSA-jmr9-qjv8-65gv: extract-zip 2.0.1

extract-zip unvalidated symlink path traversal

- `wa-link-generator` — package-lock.json

## GHSA-mrhx-c7xc-m3w5: zod 3.23.8

Zod can exhaust memory while validating oversized constrained collections

- `wa-link-generator` — package-lock.json

## GHSA-r4jh-29pc-gfqr: basic-ftp 5.3.1

basic-ftp: Uncaught exception crashes the Node.js process when a password (or resumed-download path) contains CR/LF

- `wa-link-generator` — package-lock.json

## GHSA-5pm8-86m8-9m6r: basic-ftp 5.3.1

basic-ftp: Uncaught TypeError in MLSD directory-listing parser via __proto__ fact name causes DoS in Client.list()

- `wa-link-generator` — package-lock.json

## GHSA-c475-qrg2-pj4r: basic-ftp 5.3.1

basic-ftp: Quadratic-time CPU denial of service in Client.list() Unix directory-listing parser (RE_LINE backtracking)

- `wa-link-generator` — package-lock.json
