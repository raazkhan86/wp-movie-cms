# CineHub — Database, API & Integration Specification

**Version:** 1.1  
**Database:** MySQL/MariaDB, InnoDB, `utf8mb4`  
**Conventions:** snake_case, UTC timestamps stored consistently, foreign keys, explicit indexes, migrations. Application integration: Composer + PSR-4; Symfony Routing, HttpFoundation, and Validator components only (no full Symfony Framework).

## 1. Application integration notes (v1.1)

The database layer remains PDO-based; Symfony Components do not replace MySQL, PDO, migrations, or domain services.
- Composer installs `symfony/routing`, `symfony/http-foundation`, and `symfony/validator` at versions compatible with the target PHP host.
- Symfony Routing resolves route/method matches before controller dispatch.
- HttpFoundation Request/Response objects carry HTTP input and output; controllers/services continue to use explicit application DTOs and view models.
- Symfony Validator constraints validate request DTOs. Cross-record/business rules and database integrity remain enforced in services and the database.
- Use PSR-4 namespaces for application/core classes. Keep secrets and API credentials outside public assets and never expose them in API responses.

## 2. Data model decisions

The original Master Plan proposed six tables: `movies`, `download_links`, `categories`, `movie_categories`, `admins`, and `site_settings`. This specification expands that model to support the UI Preview and the selected full scope.

Important corrections:
- Use a neutral `titles` table for both movies and series. This avoids duplicate metadata fields and supports common catalogue screens.
- Keep `seasons` and `episodes` as separate entities. A series cannot be represented correctly by one `season_episode` text field.
- Use `external_links` for both watch and authorized download destinations. The old `download_links` name was too narrow.
- Use RBAC tables rather than a single hard-coded admin role.
- Add reports, activity logs, SEO metadata, link-check history, and module settings.
- Store TMDB API credentials server-side only.

## 3. Entity relationship overview

```text
admin_users ──< admin_user_roles >── admin_roles ──< role_permissions >── permissions

titles ──< title_categories >── categories
titles (series) ──< seasons ──< episodes
titles ──< external_links
episodes ──< external_links (optional episode target)

titles ──1 seo_metadata
titles/episodes ──< content_reports
external_links ──< link_check_results
admin_users ──< admin_activity_logs
site_settings
installed_modules / module_settings
```

## 4. Table specification

The following is a logical schema blueprint. Implement each change as a versioned migration. Exact SQL types and indexes should be reviewed against the selected hosting database version.

### 3.1 `titles`
Common movie and series fields:
- `id` BIGINT UNSIGNED primary key
- `title` VARCHAR(255), required
- `slug` VARCHAR(255), unique, required
- `overview` TEXT nullable
- `poster_path` VARCHAR(500) nullable
- `backdrop_path` VARCHAR(500) nullable
- `release_date` DATE nullable
- `release_year` SMALLINT UNSIGNED nullable (derived or maintained consistently)
- `language_code` VARCHAR(12) nullable
- `content_type` ENUM('movie','series')
- `runtime_minutes` SMALLINT UNSIGNED nullable (movie or series metadata)
- `rating_value` DECIMAL(3,1) nullable
- `rating_source` VARCHAR(40) nullable
- `trailer_url` VARCHAR(1000) nullable
- `tmdb_id` BIGINT UNSIGNED nullable
- `status` ENUM('draft','published','archived')
- `published_at` DATETIME nullable
- `views_count` BIGINT UNSIGNED default 0
- `created_by`, `updated_by` admin foreign keys nullable
- `created_at`, `updated_at`, `deleted_at` timestamps

Indexes:
- unique `slug`
- (`status`, `published_at`)
- (`content_type`, `status`, `release_year`)
- `tmdb_id` (unique only if product policy guarantees one record per TMDB entity)
- FULLTEXT on title and overview where supported.

### 3.2 `seasons`
- `id`, `series_id` FK to titles
- `season_number` SMALLINT UNSIGNED
- `name` VARCHAR(255) nullable
- `overview` TEXT nullable
- `poster_path` VARCHAR(500) nullable
- `air_date` DATE nullable
- `sort_order` INT
- `created_at`, `updated_at`
- Unique (`series_id`, `season_number`)

### 3.3 `episodes`
- `id`, `season_id` FK to seasons
- `episode_number` SMALLINT UNSIGNED
- `title` VARCHAR(255)
- `overview` TEXT nullable
- `still_path` VARCHAR(500) nullable
- `air_date` DATE nullable
- `runtime_minutes` SMALLINT UNSIGNED nullable
- `status` ENUM('draft','published','archived')
- `sort_order` INT
- timestamps
- Unique (`season_id`, `episode_number`)

### 3.4 `external_links`
Replaces the original `download_links` table:
- `id`
- `title_id` FK nullable
- `episode_id` FK nullable
- `provider_name` VARCHAR(120)
- `link_type` ENUM('watch','download')
- `url` TEXT
- `quality_label` VARCHAR(40) nullable
- `file_size_label` VARCHAR(40) nullable
- `region_code` VARCHAR(12) nullable
- `availability_note` VARCHAR(255) nullable
- `authorization_confirmed` BOOLEAN default false
- `authorization_reference` VARCHAR(255) nullable
- `status` ENUM('active','disabled','needs_review') default active
- `sort_order` INT default 0
- `last_checked_at` DATETIME nullable
- `last_check_status` VARCHAR(40) nullable
- `created_by`, `updated_by` admin foreign keys
- timestamps

Constraint/business rule:
- Exactly one of `title_id` or `episode_id` must be populated.
- `link_type='download'` cannot be published unless authorization is confirmed and any required reference is recorded.
- Validate URL scheme server-side; `https` preferred. Do not accept executable or local schemes.
- A watch provider label is descriptive metadata, not a claim that the provider endorses CineHub.

### 3.5 `categories`
- `id`, `name`, `slug` unique
- `description` nullable
- `category_type` ENUM('genre','topic') default genre
- `created_at`, `updated_at`

### 3.6 `title_categories`
- `title_id` FK
- `category_id` FK
- composite primary key (`title_id`,`category_id`)

### 3.7 Admin RBAC
`admin_users`:
- `id`, `username` unique, `email` unique nullable
- `password_hash`
- `display_name`
- `status` ENUM('active','disabled')
- `last_login_at`, `password_changed_at`
- `created_at`, `updated_at`

`admin_roles`:
- `id`, `name` unique, `slug` unique, `description`

`permissions`:
- `id`, `name` unique, `slug` unique, `description`

`admin_user_roles`:
- `admin_user_id`, `role_id`, composite primary key

`role_permissions`:
- `role_id`, `permission_id`, composite primary key

Seed baseline roles: Super Admin, Admin, Editor. Seed granular permissions such as `titles.view`, `titles.create`, `titles.edit`, `titles.publish`, `titles.delete`, `episodes.manage`, `links.manage`, `reports.manage`, `settings.manage`, `themes.manage`, `plugins.manage`, `admins.manage`, `logs.view`.

### 3.8 `content_reports`
- `id`
- `title_id` nullable FK
- `episode_id` nullable FK
- `external_link_id` nullable FK
- `reason` ENUM('broken','incorrect','unsafe','unauthorized','other')
- `description` TEXT nullable
- `reporter_email` VARCHAR(254) nullable
- `status` ENUM('open','in_review','resolved','dismissed')
- `admin_note` TEXT nullable
- `resolved_by` admin FK nullable
- `resolved_at` DATETIME nullable
- `created_at`, `updated_at`
- `reporter_ip_hash` CHAR(64) nullable (hash, not raw IP, where practical)

### 3.9 `admin_activity_logs`
- `id`
- `admin_user_id` FK nullable
- `action` VARCHAR(120)
- `entity_type` VARCHAR(80)
- `entity_id` BIGINT nullable
- `summary` VARCHAR(500)
- `metadata_json` JSON nullable (never include secrets)
- `ip_hash` CHAR(64) nullable
- `created_at`
Indexes by admin/time and entity/time.

### 3.10 `seo_metadata`
- `id`
- `entity_type` ENUM('title','category','page')
- `entity_id` BIGINT nullable
- `meta_title` VARCHAR(255) nullable
- `meta_description` VARCHAR(320) nullable
- `canonical_url` VARCHAR(1000) nullable
- `robots_index` BOOLEAN default true
- `robots_follow` BOOLEAN default true
- `og_image_path` VARCHAR(500) nullable
- Unique (`entity_type`,`entity_id`)

### 3.11 `site_settings`
- `setting_key` VARCHAR(120) primary key
- `setting_value` LONGTEXT nullable
- `is_secret` BOOLEAN default false
- `updated_by` admin FK nullable
- `updated_at`

Never expose secret settings to public templates or JSON endpoints. Encrypt secrets at rest if a reliable key-management approach is available; at minimum keep keys outside public web root and restrict file/database access.

### 3.12 `installed_modules` and `module_settings`
`installed_modules`:
- `id`, `module_type` ENUM('theme','plugin'), `slug`, `version`, `status`, `manifest_json`, `activated_at`
- unique (`module_type`,`slug`)

`module_settings`:
- `id`, `module_slug`, `setting_key`, `setting_value`, `is_secret`, `updated_at`
- unique (`module_slug`,`setting_key`)

### 3.13 `link_check_results`
- `id`, `external_link_id` FK
- `checked_at`
- `result_type` ENUM('reachable','redirected','blocked','not_found','timeout','error','unknown')
- `http_status` SMALLINT nullable
- `final_host` VARCHAR(255) nullable
- `duration_ms` INT nullable
- `note` VARCHAR(500) nullable
- Index (`external_link_id`,`checked_at`)

### 3.14 Optional operational tables
- `login_attempts`: account/IP hash, attempted_at, outcome; retain only as long as needed for abuse prevention.
- `content_revisions`: title/episode revision snapshots if editorial history is required.
- `scheduled_tasks`: only if a database-backed task queue is genuinely needed; shared hosting may use cron scripts instead.
- `redirects`: old path to new canonical path when slugs change.

## 5. Data integrity rules

1. A `titles.content_type='movie'` record cannot own seasons.
2. A `titles.content_type='series'` record may own seasons; episodes belong to a season.
3. Episode numbers are unique within a season.
4. Slugs are unique across the public content namespace. If movie and series share `/title/{slug}`, enforce one global unique slug.
5. Only published titles and published episodes appear publicly.
6. A download link is not publishable until authorization is confirmed.
7. When deleting a title, use archive/soft-delete by default; permanent deletion requires permission and audit log.
8. Foreign keys use deliberate `RESTRICT`/`CASCADE` behavior. Do not cascade-delete evidence/audit records.
9. All dates/times use a documented timezone strategy; store UTC and format in configured site timezone.
10. Rating source must be shown; do not present imported third-party ratings as CineHub user ratings.

## 6. Migration strategy

- Create numbered migrations, e.g. `001_create_admin_rbac.php`, `002_create_titles.php`.
- Record applied migrations in `schema_migrations`.
- Each migration should be idempotent where practical and have a rollback plan.
- Back up database before destructive migrations.
- Do not rely on a one-time SQL paste as the only schema management method.
- Seed initial Super Admin through a secure CLI/installer flow; never hard-code a default password in source control.

## 7. Application API and AJAX contracts

The public website can be server-rendered. AJAX is optional enhancement, not a dependency for core functionality.

Suggested internal JSON routes:
```text
GET  /api/search/suggest?q=...
GET  /api/titles?type=movie&category=...&year=...&page=1
POST /api/reports
GET  /admin/api/tmdb/search?q=...
GET  /admin/api/tmdb/title/{tmdbId}
POST /admin/api/link-check/{linkId}
```

For every JSON route:
- Return `Content-Type: application/json; charset=utf-8`.
- Use a consistent shape:
```json
{
  "ok": true,
  "data": {},
  "errors": [],
  "meta": {}
}
```
- Use meaningful HTTP status codes.
- Validate and normalize all inputs.
- Enforce rate limits.
- Admin endpoints require authentication, permission checks, and CSRF protection for state-changing requests.
- Do not return internal exception messages, secrets, filesystem paths, or SQL details.

## 8. TMDB integration

Flow:
1. Admin searches by title or enters a TMDB ID in the Add/Edit Title screen.
2. Browser calls the CineHub admin endpoint, not TMDB directly.
3. PHP `TmdbService` attaches the server-side credential and calls TMDB.
4. Backend validates response structure and maps supported fields.
5. Admin sees a preview/diff.
6. Admin chooses which fields to import.
7. Backend downloads an approved poster image only after validating the image host, response type, and size, then stores a local optimized copy if licensing/terms permit.
8. Save TMDB IDs and required attribution.

Rules:
- Keep API key/token out of JavaScript and HTML.
- Use timeouts, rate limits, and cached lookups.
- Handle API errors and quota/rate-limit responses.
- Never assume imported metadata or poster grants rights to distribute a movie.
- Follow current TMDB API terms and attribution requirements.

## 9. Link checker and SSRF protection

The link checker is a high-risk outbound-request feature. Requirements:
- Only `http` and `https` URLs.
- Resolve host and reject private, loopback, link-local, multicast, and reserved IPs (IPv4 and IPv6).
- Revalidate every redirect target; cap redirect count.
- Apply strict connect/read timeouts and response-size limits.
- Do not download video files; use HEAD first and carefully fall back to a limited GET only when needed.
- Treat 403, 429, geo-blocked, login-required, and anti-bot pages as inconclusive rather than broken.
- Never run arbitrary user-supplied URL checks without rate limits and abuse controls.
- Store result history and show “last checked” time.

## 10. Sitemap and SEO data

- Generate sitemap entries from published, indexable canonical entities.
- Use `lastmod` from meaningful content changes.
- Exclude search URLs, admin URLs, drafts, archives, duplicate filter URLs, and noindex pages.
- Provide canonical URLs and configurable robots directives.
- Add JSON-LD appropriate to actual content (e.g. Movie or TVSeries where fields support it). Do not invent ratings, actors, directors, or release details.
- Use accurate Open Graph metadata and social share images.
- A sitemap plugin may subscribe to `after_content_saved`, but core URL eligibility rules remain centralized.

## 11. Backup and retention

- Daily database backup where hosting permits.
- Periodic poster/upload backup.
- Keep backups outside the public document root.
- Encrypt off-site backups where possible.
- Define retention (for example, daily short-term and weekly longer-term) based on storage capacity.
- Test restoration before production launch and after major schema changes.
- Retention for reporter email, IP hashes, login attempts, and logs must be documented and limited to operational need.
