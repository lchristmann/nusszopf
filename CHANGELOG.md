# Changelog

All notable changes to Nusszopf 2 are recorded here, in the [Keep a Changelog](https://keepachangelog.com/) format.
Versions follow [Semantic Versioning](https://semver.org/); tags carry no `v` prefix. Operator-facing impact is tagged
inline (`**Breaking:**`, `**Migration required:**`); see `docs/release/changelog.md` and `docs/release/upgrades.md`.

## [Unreleased]

## [1.0.3] - 2026-12-29

Security release: there is no migration, no new setting and nothing to do beyond the usual upgrade
(`docs/handbuch/deployment.md`). A page that was already open in a browser during the upgrade has to be reloaded once:
Livewire answers its next action with a 404, because the page lacks the origin that Livewire now checks.

### Security

- `livewire/livewire` 4.4.8→4.4.14, closing GHSA-cj62-77f8-5j8p (remote code execution through components that use
  `WithPagination`; Nusszopf has none) and GHSA-vw9g-2c4c-g767 (changing the Host bypasses persistent middleware).
- `phpseclib/phpseclib` 4.0.1→4.0.5, pulled in by `laravel/socialite`, closing GHSA-w3p9-g4p2-h3rr (unbounded PBKDF
  iteration count, CPU exhaustion) and later advisories.
- Dependency update closing the other advisories known on 2026-12-29: `laravel/framework` 13.39→13.49, the affected Symfony
  components to 8.1.15, `guzzlehttp/guzzle` 8.3.1→8.9.1, `egulias/email-validator` 4.0.4→4.0.7, `nesbot/carbon`
  3.15.1→3.17.0, `league/commonmark` 2.10.7→2.12.1, `nette/utils` 4.1.6→4.1.7 and `vlucas/phpdotenv` 5.8.0→5.8.1. Other
  minor/patch dependencies moved with them.

## [1.0.2] - 2026-11-02

Security release: there is no migration, no new setting and nothing to do beyond the usual upgrade
(`docs/handbuch/deployment.md`).

### Security

- Dependency update closing two advisories: `livewire/livewire` 4.4.6→4.4.8 (GHSA-mhf7-xp6r-6qrc, authorization bypass in
  `#[Authorize]`) and `symfony/mime` 8.1.7→8.1.10 (CVE-2026-45070, mail header injection). The Symfony components,
  `laravel/framework` (13.33→13.39) and other minor/patch dependencies moved with them. There is no migration, no new
  setting and nothing to do beyond the usual upgrade (`docs/handbuch/deployment.md`).

### Fixed

- A queued welcome or verification mail whose account was deleted before the worker sent it is dropped again instead of
  landing in `failed_jobs` (Laravel 13.39 had stopped honouring the flag).

## [1.0.1] - 2026-09-30

Documentation and links only: there is no migration, no new required setting and nothing to do for an ordinary installation
beyond the usual upgrade (`docs/handbuch/deployment.md`).

### Added

- `NUSSZOPF_DOCS_URL` (optional, defaults to the upstream GitHub Pages `…/nusszopf/handbuch`): the Handbuch website that Home
  and the guided tour link to. A fork that publishes its own Handbuch points it there.

### Changed

- **The documentation for operators and developers is now a German Handbuch** (`docs/handbuch/`, also published on the
  project site under `/handbuch/`). It replaces `docs/deployment/`, `docs/development/` and `README-DEV.md`, which are now short
  pointers. `README.md` and `CONTRIBUTING.md` are in German.
- The Home page's demo card links to the Handbuch, and the installation links on Home and in the guided tour point to the
  rendered Handbuch pages instead of Markdown on GitHub. `install.sh` and the shipped templates name the Handbuch pages.
- Dependency update: `vite` 8.3.0→8.3.1.

## [1.0.0] - 2026-09-29

The first stable release. It is `1.0.0-rc.2` plus the changes below; there is no migration, no new required setting and
nothing to do for an ordinary installation beyond the usual upgrade (`docs/deployment/operations.md`, "Upgrades"). The
maintainer tagged it as stable ahead of the P-17 sign-off that `docs/release/versioning.md` had planned; the checks
that sign-off was to cover stay open and are listed under "Known limitations" of `1.0.0-rc.1` below.

### Added

- **Public demo mode** (`NUSSZOPF_DEMO=true`, off by default): a shared, password-less demo account with fictional sample
  projects, one-button entry from Home, a guided tour through the real pages, and an hourly `demo:reset`. Nothing
  changes on an ordinary installation. See `docs/deployment/demo.md`.
- `NUSSZOPF_SOURCE_URL` (defaults to the upstream repository) for the links Home gives to the contribution and
  installation guides.

### Changed

- **Home describes the current Nusszopf.** The 2021 rework announcement, the sponsor row and the "Werde
  Fördermitglied!"/"Werde Partner:in!" options are gone; the how-to is "How To Nusszopf" with four numbered steps and "Projekte entdecken"; Profile's "Fördermitgliedschaft" (Steady) block is removed; a
  new section explains who the software is for; the Zukunftspreis 2021 is reported as received; the newsletter section
  is neutral (the Nusszopf project runs no newsletter — the feature is for each installation's operator). The project
  site (`site/`) says the same, in German throughout. Recorded in `docs/rewrite/intentional-changes.md`.
- Dependency updates reviewed from Dependabot (`laravel/framework` 13.32.0→13.33.0, `livewire/livewire` 4.4.5→4.4.6,
  `larastan/larastan` 3.12.1→3.12.2, `laravel/scout` 10.25.0→11.8.0, `@laravel/multiplex` 0.4.3→0.4.4, and the
  `github-actions` group's nine version bumps). None carries a known vulnerability at the previous versions; Scout's
  11.0 breaking changes (custom-engine `wheres` shape, `scout:delete-all-indexes` scope) do not apply here, since
  search bypasses the Scout query builder entirely (`App\Services\Search\ProjectSearch`) and no custom engine or that
  command is used. `cropperjs` 1.6.3→2.2.0 (also open from Dependabot) is deliberately **not** applied: v2 replaces the
  constructor API this app uses with a Web Components rewrite and needs a dedicated migration, not a version bump.

## [1.0.0-rc.2] - 2026-09-27

The second release candidate. `1.0.0-rc.1` was published but cannot be installed with its own `install.sh`: the
installer asked GitHub for `.env.production.example`, and GitHub serves an asset that starts with a dot under another
name. Everything else of `1.0.0-rc.1` is unchanged; its section below still describes the application. It is the
"to" of the first real upgrade test from `1.0.0-rc.1`.

### Fixed

- `install.sh` and the release now use the asset name `env.production.example`, so
  `sh install.sh <url> 1.0.0-rc.2` and `sh install.sh --upgrade 1.0.0-rc.2` work from the published release. Install a
  candidate by naming it: GitHub's `releases/latest` does not point at a pre-release (`docs/deployment/README.md`).
- "Speichern" in the avatar dialog is offered only once the picture can be saved. Before, it was enabled as soon as the
  file had been read; a click before the cropper had loaded (a slow connection) did nothing and showed nothing.

## [1.0.0-rc.1] - 2026-09-26

The first release candidate of Nusszopf 2, the faithful reimplementation of the historical Nusszopf on PHP 8.5,
Laravel 13, Livewire 4, PostgreSQL, Redis and Meilisearch. It is a pre-release: there is no earlier release to upgrade
from, so a fresh install is the only path (`docs/deployment/README.md`). Do not put it in front of real users before its
release checks are recorded in `docs/release/parity/P-16-release.md`.

### Added

- The historical product, screen for screen: home, search (projects and requests, category filters, "Mehr laden"),
  project pages with requests, contact, the visitor counter and "Projekt melden", the project editor with its rich-text
  editor, My Projects, the profile with avatar upload and cropping, account deletion, the newsletter, the legal pages,
  error pages, sitemap, `robots.txt` and Open Graph tags. The historical design is a hard requirement and is guarded by
  a visual-regression suite.
- Self-hosting: two images (`ghcr.io/lchristmann/nusszopf-php-fpm` and `…/nusszopf-web`, `linux/amd64` and
  `linux/arm64`), a production `docker-compose.yaml`, `.env.production.example` and `install.sh`, published with each
  release. Install, upgrade, backup, restore, rollback, search-index recovery and health checks are documented in
  `docs/deployment/`.
- Login by e-mail or username and by Google (optional), password reset, a welcome mail and a login-lockout notice.
  E-mail verification gates only the personal contact and the newsletter (BUG-030). Registration is throttled per IP
  instead of Auth0's captcha.
- Double opt-in on every newsletter path, with neutral, idempotent answers (BUG-011, BUG-032…034), and an operator
  export of subscriptions.
- Seven mail types, sent through the queue by Resend or any SMTP relay (`docs/email/README.md`).
- `php artisan nusszopf:health`, `/health` (with a token, reporting the version, the queue and `failed_jobs`) and
  `php artisan search:reindex`, the one documented command that rebuilds the search index from PostgreSQL.
- Queue-backed search indexing with retries and visible failures (replacing silently failing webhooks), a scheduler
  container and a Redis append-only file, so a Redis crash does not lose queued jobs.

### Changed

Deliberate differences from the historical Nusszopf, each recorded with its evidence and regression test in
`docs/rewrite/intentional-changes.md`:

- Authentication is enforced on the server before any protected markup is sent, not client-side after the page loaded.
- A request (Gesuch) is publicly visible only while its project is; search shows only what anyone may see and re-checks
  every hit against the database.
- Project view counters are incremented by the server only (BUG-017's `contactRequests` is not reproduced); the dedupe
  is a signed cookie.
- Search hits are escaped and only the highlight is markup (BUG-029); equally ranked hits are ordered oldest first
  (BUG-047).
- A social login no longer overwrites an avatar the user has set. Avatar uploads are re-validated and re-encoded on the
  server (BUG-031).
- Contact-mail sets `Reply-To` to the visitor; the contact form is validated and escaped server-side.
- Four copy typos, three low-contrast colours and the focus indicator, Escape handling, accessible names, error
  association and heading order were corrected to the WCAG-based bar of decision A-7 (BUG-039…044).
- Sitemap, `robots.txt` and Open Graph URLs use this instance's own address (BUG-035…037).
- Social sign-in, mail, geocoding and legal texts are operator-provided: the legal pages ship as examples with
  placeholders that each operator must replace (`legal/`, `docs/legal/`).

### Fixed

- Period validation ignoring a flexible period's stale dates (BUG-022), stored dates shifting by a day (BUG-023),
  mislabelled list buttons (BUG-024), whitespace-only titles and goals (BUG-026), and a project and its requests not
  being created together (BUG-027).

### Security

- Security headers and a Content-Security-Policy on every response (BUG-046).
- The security review (`docs/release/parity/P-04-security.md`) found and fixed one High and four Medium issues before
  this release: mailed links taking their host from the request (password-reset takeover), an untrusted
  `X-Forwarded-For` in the production template, an unlimited "Passwort vergessen", an avatar upload that could kill a
  PHP worker with a tiny image, and sessions surviving a password reset (which now ends the account's other sessions).
  Six lower findings were fixed as well.
- `composer audit` and `npm audit` report nothing; the whole Git history was scanned for secrets.

### Known limitations

Recorded and tracked, not waived; the release checks are listed in `docs/release/parity/P-16-release.md`.

- Rendering of the seven mails in Gmail, Outlook and Apple Mail, and a real-iPhone and real-Android pass, are checked
  during the release-candidate phase; until the page says so, they are unverified.
- Mail through a generic SMTP relay with real TLS was not exercised (Resend was). Provider rate limiting (429),
  greylisting and outages are unmeasured.
- Queue jobs are delivered at least once: a mail queued at the moment of a worker crash can be sent twice.
- Backups are not encrypted and stale backups are not alerted on (decision B2); the operator owns both.
- A screen-reader listening pass has not been performed.
