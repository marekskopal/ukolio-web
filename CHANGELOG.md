# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.4] - 2026-12-25

### Changed

- FrankenPHP upgraded to 1.14.3 (PHP stays at 8.5.14), with a refreshed
  `php-v8js` script extension image.
- `marekskopal/router` upgraded to 2.0: conflicting or invalid routes now fail
  when the application starts instead of when a request reaches them. The API
  routes are unchanged.
- Backend dependencies bumped: `predis/predis` 3.8.2, PHPStan 2.4.1, and
  PHPUnit 13.5.5.
- Frontend dependencies bumped: Angular 22.3.4, `@angular/cdk` 22.3.5,
  `marked` 18.4.4, `@analogjs/vite-plugin-angular` 3.2.1, Sass 2.3,
  angular-eslint 22.9, typescript-eslint 8.77, and Playwright 1.66.1.

### Security

- Transitive `phpseclib/phpseclib` (via `php-amqplib`) upgraded to 4.0.5,
  fixing 13 advisories, four of them high severity: GHSA-478c-p38v-pmrx,
  GHSA-xhwq-rw23-wrqv, GHSA-5hm9-gccv-p9qx, and GHSA-r4vx-8c4x-f5m8.

**Upgrade notes:** rebuild the backend and frontend images. No database
migrations.

## [1.5.3] - 2026-12-18

### Changed

- PHP upgraded to 8.5.14 (FrankenPHP 1.14.2), with the `php-v8js` script
  extension rebuilt for it.
- Backend dependencies bumped: Symfony components 8.2, `firebase/php-jwt`
  7.3.1, `php-amqplib` 3.8, `marekskopal/orm` 2.0.4, PHPStan 2.4, and
  PHPUnit 13.5.4.
- Frontend dependencies bumped: Angular 22.3.3, `@angular/cdk` 22.3.4,
  `@ngx-translate` 18.2, `marked` 18.4.2, `monaco-editor` 0.58,
  `@analogjs/vite-plugin-angular` 3.2, Sass 2.1, typescript-eslint 8.76,
  ESLint 10.17, Vitest 5.1.2, and Playwright 1.66.
- Base images bumped: Node 26.15.1, nginx 1.31.11, Redis 8.12.2,
  RabbitMQ 4.4.2, Memcached 1.6.47, Mailpit 1.35, and Adminer 6.3.2.
- GitHub Actions workflows moved to the latest major versions of their
  actions.

### Security

- `predis/predis` upgraded to 3.8.1, fixing GHSA-wv76-v8xg-gx83.
- Transitive `dompurify` (via `monaco-editor`) overridden to 3.5.1, fixing
  GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q.
- Transitive `minimatch` (dev tooling) upgraded to 11.0.13, fixing
  GHSA-3924-r96c-gp9w.

**Upgrade notes:** rebuild the backend, frontend, and proxy images and pull
the new `redis`, `rabbitmq`, and `memcached` images. No database migrations.

## [1.5.2] - 2026-11-19

### Changed

- PHP upgraded to 8.5.13 (FrankenPHP 1.13.6), with the `php-v8js` script
  extension rebuilt for it.
- Backend dependencies bumped: `firebase/php-jwt` 7.2.2, `ramsey/uuid` 4.10,
  PHPStan 2.3.7, and PHPUnit 13.4.8.
- Frontend dependencies bumped: `@angular/cdk` 22.3, `marked` 18.2.1,
  angular-eslint 22.8, typescript-eslint 8.73, ESLint 10.15, Vitest 5.1.1,
  and Playwright 1.65.1.
- Base images bumped: nginx 1.31.9, RabbitMQ 4.4.1, and Mailpit 1.34.

### Security

- Transitive `minimatch` (dev tooling) upgraded to 11.0.9, fixing
  GHSA-g3hv-75wg-m249.

**Upgrade notes:** rebuild the backend, frontend, and proxy images and pull
the new `rabbitmq` image. No database migrations.

## [1.5.1] - 2026-11-14

### Fixed

- The priority dropdown in the board's task drawer is no longer empty after
  a page reload or when opening a task from a direct link
  (`?task=<CODE>`). The board now waits for the current workspace before
  loading priorities, as it already did for tags.

### Changed

- MariaDB upgraded to the 12.3 LTS (from 11.8). The `db` service sets
  `MARIADB_AUTO_UPGRADE=1`, so `mariadb-upgrade` runs on the first start
  against an existing data directory.
- Node.js upgraded to the 26 LTS (26.13.1) for the frontend build image and
  CI.
- Backend dependencies bumped: `nette/caching` 4.0, PHPUnit 13.4.7, and
  `laminas/laminas-httphandlerrunner` 2.15.
- Frontend dependencies bumped: Angular 22.2.6 (CLI/CDK/build 22.2.7),
  jsdom 31, `marked` 18.2, sass 1.108.2, and
  `@analogjs/vite-plugin-angular` 2.9.7.
- Base images bumped: Composer 2.11.2.

**Upgrade notes:** back up the database before upgrading. MariaDB data
upgraded to 12.3 can't be downgraded. Then rebuild the backend and frontend
images and pull the new `mariadb` image.

## [1.5.0] - 2026-11-10

### Added

- Admins and Owners can rename a project inline by clicking its title in the
  board header. Agents get the matching MCP `update_project` tool, which
  changes the name and/or description (Admin/Owner only). Renaming regenerates
  the project prefix, so task codes change too (e.g. `OLD-12` → `NEW-12`).

### Security

- The MCP `create_project` and `delete_project` tools now require the
  project-management permission (`canManageProjects`), as the web API does.
  Before this, Members could create and delete projects over MCP.
- MCP sessions are bound to the authenticated user (`mcp/sdk` 0.10). A
  session id replayed with another user's token gets `404`.

### Fixed

- A request body missing a required key always returns `400`. Before this,
  the response depended on which error handler was active.

### Changed

- Backend dependencies bumped: `mcp/sdk` 0.10 (with the namespace changes
  that came with it) and `symfony/mercure` 0.10.
- Frontend dependencies bumped within their major versions: Angular 22.2.5,
  ngx-translate 18.1, `marked` 18.1.3, Vitest 5.1, Playwright 1.65, ESLint
  10.14, and typescript-eslint 8.72.2.
- Base images bumped within their major versions: FrankenPHP 1.13.5 (PHP
  8.5.12), Node 24.22.2, nginx 1.31.8, Redis 8.10.3, Adminer 6.3.0, Mailpit
  1.33, Composer 2.11.1, and `mlocati/php-extension-installer` 2.13.2.
  **Upgrade notes:** rebuild the backend, frontend, and proxy images.

## [1.4.0] - 2026-10-23

### Added

- **User avatars.** Upload a profile picture (JPEG, PNG, or WebP, up to 1 MB)
  in Settings, or remove it to go back to initials. The backend fixes EXIF
  rotation, crops the image to a centered square, and re-encodes it to a
  256×256 WebP, which also strips metadata such as location. Pictures appear
  on board cards, in the task drawer (assignee, mentions), on comments, in the
  tasks grid, in workspace member lists, in the admin user list, and in the
  top bar. `avatarUrl` is added to the current-user, workspace-member, and
  admin-user responses, and comments carry `authorAvatarUrl`.
  Images are served from `GET /api/avatars/{userId}/{key}` without
  authentication, because `<img>` can't send the bearer token and the bucket
  stays private. The key changes on every upload, so responses are cached as
  immutable. nginx serves the route from its own rate-limited location.
  **Upgrade notes:** rebuild the backend image (it now installs the `gd` and
  `exif` PHP extensions) and the proxy image, then run the migrations.
- The open task is reflected in the URL as `?task=<CODE>` on the board and on
  every Tasks view (list, calendar, timeline). Opening, closing, a pasted link,
  and Back/Forward all keep the drawer in sync.
- Clicking the task code in the drawer header copies the task's board link to
  the clipboard.

### Fixed

- Links in notification emails, the notification bell, and global search now
  open the task they point to. Opening a related task from another project
  switches the board to that project.

## [1.3.1] - 2026-10-21

### Security

- The backend image runs on **PHP 8.5.12** (`dunglas/frankenphp:1.13.1-php8.5.12-alpine`),
  which fixes state corruption via bailout in the engine core
  (GHSA-w8hw-w9fx-j79w, GHSA-6wmf-4rv5-p3rp) plus several use-after-free and
  crash bugs.
  **Upgrade notes:** rebuild and redeploy the backend image.
- Frontend build and test dependencies are refreshed to patched versions:
  `fast-uri`, `brace-expansion`, `browserslist`, `immutable`,
  `source-map-js`, and `baseline-browser-mapping`. `vite` 8.3.5 and
  `dompurify` 3.4.17 are forced through pnpm overrides because
  `@angular/build` and `monaco-editor` pin older exact versions.

### Fixed

- Parallel tool calls in one MCP session no longer overwrite each other's
  session state. `mcp/sdk` 0.9 answers each POST with its own responses
  instead of draining a shared queue, and requests of one session are
  serialized by a Redis-backed per-session lock (`SymfonyLockSessionLock`,
  keys `mcp:lock:*`). Empty JSON objects in `structuredContent` stay `{}`.

### Changed

- Base images bumped within their major versions: Node 24.22.1, nginx 1.31.7,
  RabbitMQ 4.4.0, Adminer 6.1.2, and `mlocati/php-extension-installer` 2.12.3.

## [1.3.0] - 2026-10-10

### Changed

- The backend runs on **`marekskopal/orm` 2.0** (and `orm-migrations` 2.0).
  Updates write only the columns that actually changed, so two actors editing
  different fields of the same task (say an MCP agent and a human) no longer
  overwrite each other's change, and saving an unchanged entity costs no query.
  Lazy relations load in batches, which removes N+1 queries when board and list
  views read each task's status, priority, and assignee. Prepared statements are
  reused per connection, and the database connection opens on the first query.
- The ORM schema is **dumped to `backend/var/orm-schema.php` during the image
  build** (`php bin/console orm:schema-dump`) and loaded from there under
  opcache, instead of scanning entity attributes and caching the result in
  memcached. Without the file (dev/test bind mount) the schema is built at
  process start, so after changing an entity you restart the backend instead of
  flushing memcached.
  **Upgrade notes:** rebuild the backend image. The old `Orm`/`Schema` memcached
  entry is no longer read and expires on its own.
- Deleting a task removes it and everything attached to it (field values, files,
  relations, checklist items, watchers, recurrence, tags) **in one transaction**.
  Before, a failure partway through could leave a half-deleted task. Stored file
  objects are removed only after their rows are gone.
- Writes that used to go row by row are batched into one transaction: reordering
  statuses, priorities, tasks, and checklist items (the moved row and its
  shifted siblings now save together), tag and custom-field-value sync,
  mark-all-read, unassigning a departing member's tasks, deleting a field or a
  comment thread, and account self-deletion. New projects write their default
  workflow and its three statuses together, and a recurring task's next
  occurrence copies the checklist with a single insert.
- `search:reindex` keeps memory bounded by the largest project instead of the
  whole installation.
- The frontend no longer loads **zone.js**. The app already ran with zoneless
  change detection, so the polyfill only added bundle weight and patched
  browser APIs for nothing.
- FrankenPHP 1.13.1, Angular 22.2.2, predis 3, and the remaining backend,
  frontend, and Docker image dependencies updated to their latest minor/patch
  releases. The unused Redis-backed cache storage (and the `contributte/redis`
  dependency) was removed; the PSR cache stays on Memcached.

## [1.2.0] - 2026-10-05

### Changed

- The realtime hub speaks **Mercure protocol 1.0**. FrankenPHP 1.13 bundles a
  Mercure release that only accepts the old `publisher_jwt`/`subscriber_jwt`
  setup in a relaxed compatibility mode, so the hub now trusts a single
  `ukolio` issuer (`issuer` block in `backend/Caddyfile`) and the backend mints
  RFC 9068 access tokens (`typ: at+jwt`, `iss`, `aud`, `exp`) whose grants ride
  in an RFC 9396 `authorization_details` claim instead of the legacy `mercure`
  claim (`MercureAccessToken`). The browser subscribes with `?match=` — the hub
  answers the old `?topic=` with `400`.
  **Upgrade notes:** the token audience defaults to `MERCURE_PUBLISH_URL`; set
  `MERCURE_RESOURCE_IDENTIFIER` only if the hub must be addressed by a different
  URL. Open tabs running the previous frontend lose live updates until they
  reload, and subscriber cookies issued before the upgrade are rejected until
  the next sign-in or token refresh replaces them — nothing else is affected.
- FrankenPHP 1.13 / PHP 8.5.11, Angular 22.2, and the remaining backend,
  frontend, and Docker image dependencies updated to their latest minor/patch
  releases. Adminer (dev profile) moves to 6.1.

### Fixed

- `docker compose up` failed again, this time with `unauthorized` on the MinIO
  pull: quay.io stopped serving the image too. The compose file now uses the
  community-maintained `pgsty/minio` build — same CLI and `RELEASE.*` tags, and
  it reads existing data volumes unchanged.

## [1.1.0] - 2026-09-17

### Added

- The admin user list shows a **Last login** column. It is stamped when a user
  proves their identity (password or Google sign-in), not on a token refresh —
  a refresh extends an existing session rather than starting one, so counting it
  would make every dormant account look active. Null until the account signs in
  for the first time after upgrading.
- The admin workspace list and detail show **project and task counts**, so how
  much work a workspace actually holds is visible without opening it.

### Fixed

- Code blocks in rendered markdown were unreadable. The preview painted `pre`
  with the theme's text/text-inverse pair, so blocks inverted against the rest
  of the UI in dark mode, and the generic `code` rule also matched the `<code>`
  nested inside `<pre>`, re-applying a muted background while the text kept the
  inverse colour — white on light grey in light mode, dark on dark grey in dark
  mode. Code now has dedicated theme-aware tokens and `pre` is styled once.
- `docker compose up` failed on every install with `pull access denied for
  minio/minio`: MinIO's images are no longer published to Docker Hub. The
  compose file now pulls the identical release from quay.io.

## [1.0.2] - 2026-09-10

### Fixed

- Scheduled scripts were dispatched but never executed. The script-worker runs
  as the unprivileged `ukolio-script` user (uid 10001, added in 1.0.1's
  hardening) and could not append to the shared `/app/log` files owned by the
  root-run processes. Tracy throws when it cannot write, that throw escaped the
  consume callback before the message was acked or nacked, and after three fast
  restarts supervisord left the `script-run` queue with no consumer at all — so
  every scheduled run since piled up unprocessed. The worker now logs to its
  own `/app/log/script` directory (`BACKEND_LOG_DIR`, prepared by the new
  container entrypoint), and a logging fault can no longer abort the caller: it
  falls back to stderr via `SafeLogger`.
- `supervisorctl` works inside the backend container again (`[unix_http_server]`
  / `[supervisorctl]` / `[rpcinterface]` sections were missing, so
  `supervisorctl status` failed with "ini file does not include supervisorctl
  section" and a dead program could not be inspected or restarted).
- The queue consumers tolerate a dependency that is briefly unreachable at boot
  (`startretries=30`): the default of three start retries was exhausted within
  seconds of a RabbitMQ restart, disabling the queues until the next deploy.

## [1.0.1] - 2026-07-03

### Fixed

- Scheduled automation scripts, due-date reminders, and recurring-task
  spawning now actually run: the backend container ships a built-in
  supercronic cron (`scripts:tick` every minute, `notifications:due-tick` and
  `recurring-tasks:tick` hourly) instead of relying on a host cron that
  operators had to install by hand.
- MCP `list_scripts` / `get_script` (and script create/update responses) now
  report the real `runCount` and `lastStatus` instead of always `0` / `null`.
- DEPLOY.md worker-restart instructions now use `pkill` (supervisord respawns
  the process); the documented `supervisorctl restart` command never worked.

## [1.0.0] - 2026-07-03

First public release. Ukolio is a minimalistic, multi-tenant project & task
manager where AI agents (over MCP) and humans (over the web UI) are equal
first-class actors.

### Added

- **Projects, tasks & views** — projects with customizable per-project
  workflows (statuses), tasks rendered as board, table, calendar, and timeline;
  priorities, tags, custom fields, due/start dates, and task archiving.
- **Task collaboration** — markdown descriptions, threaded comments with
  `@mentions`, checklists, subtasks and typed task relations, file attachments,
  duplication, and reusable task templates.
- **Recurring tasks** — daily/weekly/monthly/cron cadences with a single-carrier
  invariant and hybrid (event- and cron-driven) spawning.
- **Multi-tenancy & roles** — workspaces with Owner/Admin/Member roles,
  invitations, ownership transfer, and a SystemAdmin surface for cross-workspace
  administration.
- **Notifications** — in-app notification center with a realtime bell (Mercure),
  task watchers, and email notifications for mentions, assignments, and
  due-date reminders.
- **MCP server** — OAuth 2.1 + PKCE-secured Streamable HTTP transport exposing
  the full task/project surface plus search, events, and a sandboxed automation
  scripting layer, so agents can plan, create, move, and close work.
- **Automation scripts** — admin-authored JavaScript automations running in a
  V8 sandbox, triggered on events or a cron schedule.
- **Search** — typo-tolerant full-text search across tasks (Meilisearch).
- **Realtime** — live board/task updates and notification pings via a Mercure
  hub.
- **Internationalization** — English and Czech, on both the web UI and
  transactional emails.
- **Authentication** — email/password and Google sign-in for the web UI, with
  email verification and password reset.

### Security

- OAuth dynamic client registration now rejects non-`https` `redirect_uri`
  values (loopback `http` still allowed), closing a stored-XSS vector in the app
  origin; the frontend authorize flow additionally guards the redirect sink.
- The V8 automation-script worker now runs as an unprivileged user instead of
  root, so a sandbox escape no longer lands with full container privileges.
- Logout now expires the HttpOnly Mercure subscriber cookie, preventing a
  subsequent user on a shared browser from resuming the previous session's
  realtime stream.

### Fixed

- Malformed or invalid request bodies (bad JSON, missing/mistyped fields) now
  return `400 Bad Request` instead of `500`, and are logged at warning rather
  than error level.

[Unreleased]: https://github.com/marekskopal/ukolio/compare/v1.5.4...HEAD
[1.5.4]: https://github.com/marekskopal/ukolio/releases/tag/v1.5.4
[1.5.3]: https://github.com/marekskopal/ukolio/releases/tag/v1.5.3
[1.5.2]: https://github.com/marekskopal/ukolio/releases/tag/v1.5.2
[1.5.1]: https://github.com/marekskopal/ukolio/releases/tag/v1.5.1
[1.5.0]: https://github.com/marekskopal/ukolio/releases/tag/v1.5.0
[1.4.0]: https://github.com/marekskopal/ukolio/releases/tag/v1.4.0
[1.3.1]: https://github.com/marekskopal/ukolio/releases/tag/v1.3.1
[1.3.0]: https://github.com/marekskopal/ukolio/releases/tag/v1.3.0
[1.2.0]: https://github.com/marekskopal/ukolio/releases/tag/v1.2.0
[1.1.0]: https://github.com/marekskopal/ukolio/releases/tag/v1.1.0
[1.0.2]: https://github.com/marekskopal/ukolio/releases/tag/v1.0.2
[1.0.1]: https://github.com/marekskopal/ukolio/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/ukolio/releases/tag/v1.0.0
