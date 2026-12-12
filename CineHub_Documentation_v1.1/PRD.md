# CineHub Custom Movie CMS — Product Requirements Document (PRD)

**Document version:** 1.1  
**Status:** Development baseline  
**Product:** CineHub (working project name)  
**Backend:** Custom PHP MVC + MySQL/MariaDB  
**Frontend:** Server-rendered PHP views, CSS Grid + Flexbox, Vanilla JavaScript, Alpine.js  
**Hosting target:** Apache/cPanel-compatible shared hosting first; VPS-compatible  
**Content policy:** Movie/series metadata, trailers, official watch destinations, and only legally authorized download destinations. CineHub does not host or stream video files.

---

## 1. Product summary

CineHub is a lightweight, SEO-oriented Movie and Web Series discovery/listing CMS. It provides a public catalogue and a protected administration panel. Administrators can create and manage movie and series records, seasons and episodes, categories/genres, posters, trailers, and external viewing or authorized download destinations.

The CMS is built with a small custom MVC architecture rather than WordPress or a full-stack PHP framework. It uses selected Symfony Components (Routing, HttpFoundation, and Validator) for proven request, routing, and validation primitives. Its extension model supports selectable frontend themes and controlled plugins.

The supplied CineHub UI Preview is the visual reference for:
- Public homepage and content-card catalogue
- Movie/series detail page with trailer and external watch destinations
- Admin dashboard
- Add/edit title form
- Category management
- Plugins and settings
- Reports
- Theme selection

The supplied Custom Movie CMS Master Plan is the technical starting point for:
- PHP version compatible with the selected Symfony Component releases and the target cPanel host; verify the host before choosing package major versions.
- Composer with PSR-4 autoloading.
- Symfony Components only: Routing, HttpFoundation, and Validator (not the full Symfony Framework).
- PDO, MySQL/MariaDB
- Front controller and clean URLs
- Models/controllers/views separation
- Hooks and modular theme/plugin loading
- Alpine.js for small reactive controls such as the dynamic external-link repeater; Vanilla JS for simple standalone browser behavior.
- CSS Grid for catalogue/dashboard layouts and Flexbox for navigation and component alignment.
- TMDB importer and XML sitemap plugin

This PRD turns those references into testable product requirements. Where the references did not define behavior, this document marks a proposed baseline decision.

## 2. Product goals

1. Publish a searchable, navigable catalogue of movies and web series.
2. Provide accurate metadata and clear external destinations for watching content.
3. Allow authorized administrators to manage catalogue content without editing code.
4. Support movies and episodic series without forcing episodes into a movie-only data structure.
5. Keep the application lightweight and deployable on common PHP hosting.
6. Make frontend presentation replaceable through themes.
7. Allow additional capabilities through plugins without modifying core files.
8. Provide basic content quality controls, broken-link reports, SEO metadata, and operational visibility.

## 3. Non-goals and boundaries

The first release will **not**:
- Upload, store, transcode, or stream movie/video files.
- Circumvent subscriptions, DRM, geo-restrictions, paywalls, or access controls.
- Publish unauthorized copyrighted download links.
- Scrape private or access-controlled websites.
- Provide a public user account, watchlist, ratings/reviews, comments, or subscription system unless approved as a later phase.
- Guarantee that a third-party link remains available; link status is time-dependent.
- Guarantee TMDB data completeness or availability.
- Include a general-purpose public plugin marketplace or automatic installation of arbitrary third-party PHP code.

A download destination may be recorded only when the site operator has documented authorization to link to or distribute that download. A third-party link is not automatically lawful merely because it is hosted elsewhere.

## 4. Users and roles

### 4.1 Public visitor
- Browse published movies and series.
- Search and filter the catalogue.
- Open a movie or series detail page.
- View trailer information and external watch/download destinations.
- Report a broken, misleading, unsafe, or unauthorized link.
- Navigate category, genre, year, and content-type archives.

No visitor account is required for the initial release.

### 4.2 Super Admin
- Full access to all admin functions.
- Create, edit, disable, and delete administrator accounts.
- Assign roles and permissions.
- Manage themes, plugins, settings, integrations, and security-sensitive configuration.
- Review activity logs and operational reports.

### 4.3 Admin
- Manage titles, seasons, episodes, categories, external links, reports, and routine site settings according to permissions.
- Cannot change Super Admin credentials or override protected system settings unless explicitly granted.

### 4.4 Editor
- Create and edit content.
- Submit content for review or publish only if the `content.publish` permission is granted.
- Cannot manage administrator accounts, plugins, themes, or security settings by default.

**Permission model:** Role-based access control (RBAC), with permissions checked server-side on every protected action. Hiding a menu item is not access control.

## 5. Product scope and release priorities

### P0 — MVP / must-have
- Public homepage, content detail pages, category pages, search, pagination.
- Movie CRUD and series CRUD.
- Seasons and episodes for series.
- Categories/genres and many-to-many assignment.
- External watch and authorized download destinations.
- Admin login/logout, session security, CSRF protection.
- Admin dashboard and content list.
- Poster upload with validation and WebP conversion where supported.
- Basic settings: site title, tagline, logo/favicon, pagination, social links.
- SEO title/description, canonical URL, Open Graph basics, JSON-LD.
- Visitor link-report submission and admin report queue.
- Activity logs for important admin actions.
- Sitemap and robots.txt output.
- Responsive default dark theme matching the supplied UI direction.

### P1 — after MVP foundation
- TMDB lookup/import (server-side API calls).
- Theme manager with manifest validation and safe activation.
- Plugin manager with activation/deactivation checks.
- Link checker for configured external destinations.
- More detailed reports and dashboard charts.
- Light theme.
- Ads placement settings and controlled ad snippets.
- Advanced search filters and sorting.
- Database backup/restore workflow or documented scheduled backup tooling.

### P2 — optional future work
- Additional themes and first-party plugins.
- Multi-language content fields and localized UI.
- Scheduled publishing.
- Import/export (CSV).
- Editorial review workflow with revisions.
- Public user accounts, watchlists, ratings, or comments.
- Multi-site/multi-tenant support.

## 6. Public website requirements

### 6.1 Global layout
- Responsive header with site logo/title, primary navigation, and search.
- Navigation items based on enabled public routes: Home, Movies, Web Series, Categories.
- Mobile navigation must be usable without hover.
- Footer includes About, Privacy Policy, Contact, copyright, and configured social links.
- The site must clearly state that CineHub lists external destinations and does not host video files.
- Third-party trademarks and API data disclaimers must be displayed where appropriate.

### 6.2 Homepage
- Display a configurable number of published items (default 24).
- Show Latest Movies & Web Series sections or a unified latest-content feed.
- Display poster, title, year, content type, and optional rating.
- Genre/category filter links or pills.
- Pagination with crawlable page URLs.
- Empty state when no published content exists.
- Posters use lazy loading below the fold and meaningful alt text.

### 6.3 Catalogue/archive pages
- Movie archive, series archive, and category/genre archive.
- Filters: content type, category/genre, release year, language.
- Sorting: newest, oldest, title; rating only if rating data is available and reliable.
- Filter state must be represented in query parameters so URLs can be shared.
- Pagination must preserve active filters.
- Do not index thin or empty filter combinations by default; canonical/noindex policy must be configurable.

### 6.4 Search
- Search title and synopsis/overview.
- Minimum query length and rate limit to reduce abuse.
- Search results must include only published content.
- AJAX suggestions may be added, but the normal search URL must work without JavaScript.
- Escape all search terms and use parameterized queries.

### 6.5 Movie detail page
Based on the supplied “Doosra Shehar - CineHub” concept:
- Title, poster, release year, language, content type, rating (if present), synopsis.
- Trailer link or embedded trailer modal, only from supported/allowed providers.
- Share action using the current canonical URL.
- “Where to Watch” destinations grouped by provider or link type.
- Authorized download destinations may be displayed separately and clearly labeled.
- Similar titles based on shared categories/genres.
- Report-link action.
- No misleading “Watch now” label when the destination is not a legitimate viewing provider.
- Show last-checked/link-status information only if a real check has been performed.

### 6.6 Series detail page
- Series metadata and synopsis.
- Season list and episode list.
- Episode detail or season/episode panel.
- External watch/download destinations attached to the relevant episode, with optional series-level destinations.
- Clearly label season and episode numbers.
- Missing episode data must not break the page.

### 6.7 External destination behavior
- Store destination URL, provider label, type (`watch` or `download`), optional quality/file-size metadata, region/availability note, authorization note/reference, and sort order.
- Validate URL scheme and reject `javascript:`, `data:`, `file:`, and other unsafe schemes.
- External links open with safe `rel="noopener noreferrer"` when opening a new tab.
- Do not proxy or mirror third-party video files.
- Do not use a countdown/ad gate to obscure the true destination in the MVP.
- For download links, require an authorization confirmation by an administrator and retain the record in the audit log.

### 6.8 Visitor reports
- A visitor can report a destination as broken, incorrect, unsafe, unavailable, or potentially unauthorized.
- Form includes reason and optional description; do not require an account.
- Add rate limiting, CSRF or an equivalent anti-abuse mechanism, and a honeypot/CAPTCHA option.
- Do not expose reporter email publicly. Email should be optional and retained only if needed to respond.
- Duplicate reports should be grouped or rate-limited.

## 7. Admin panel requirements

### 7.1 Authentication
- Login using username/email and password.
- Passwords stored with `password_hash()` and checked with `password_verify()`.
- Regenerate session ID after login and privilege changes.
- Secure, HttpOnly, SameSite cookies; Secure flag on HTTPS.
- Login throttling and temporary lockout/rate limit.
- Logout invalidates server-side session.
- Password reset is out of scope for initial MVP unless email delivery is configured; Super Admin can reset an admin password.

### 7.2 Dashboard
- Summary cards: published movies, published series, episodes, external links, pending reports.
- Recent content and recent admin activity.
- Quick links to add a movie/series and review reports.
- Views count is approximate and must use a documented counting method; exclude obvious bots where practical.

### 7.3 Content management
- Create, edit, preview, publish, unpublish, archive, and delete content.
- Auto-generate slug with manual override and uniqueness validation.
- Fields: title, slug, synopsis, poster, release year/date, language, content type, status, trailer URL, rating/source, categories, SEO fields.
- Save as draft by default for Editor role unless publish permission exists.
- Soft-delete or archive content where practical; permanent deletion must be permission-gated and logged.
- Prevent orphaned seasons, episodes, links, and category relationships.

### 7.4 Seasons and episodes
- Create/edit/delete seasons under a series.
- Create/edit/delete episodes under a season.
- Fields include season number, episode number, title, synopsis, release date, runtime, poster/still, and status.
- Enforce unique season number per series and unique episode number per season.
- Reordering must be deterministic.

### 7.5 External link repeater
The supplied plan specifies an Alpine.js repeater. It must support:
- Add, remove, and reorder rows without page reload.
- Fields: provider/server name, link type, URL, optional quality, optional file size, optional season/episode association, region, sort order, authorization confirmation/reference.
- Server-side validation remains mandatory even when client-side validation exists.
- Validate each URL and reject unsafe schemes.
- A failed row must show a clear field-level error and must not silently disappear.

### 7.6 Categories
- Create, edit, and delete categories/genres.
- Unique slug.
- Assign categories to movies and series.
- Prevent deletion or provide a clear reassignment strategy when category is in use.

### 7.7 Reports
- Tabs/status filters: Open, In Review, Resolved, Dismissed.
- Report detail includes content, destination, reason, submission time, and status history.
- Admin actions: mark in review, resolve, dismiss, add internal note.
- A report must not automatically remove a link; a permitted admin makes the decision.
- Link checker findings and visitor reports should be distinguishable.

### 7.8 Themes and plugins
- List installed themes/plugins from controlled directories and manifests.
- Show name, version, author, compatibility, active/inactive status.
- Validate manifest structure before display/activation.
- Only activate code from trusted, administrator-managed files.
- Do not support arbitrary remote PHP installation in the MVP.
- Theme activation must have a fallback theme and rollback path.
- Plugin activation must run compatibility checks and record failures.

### 7.9 Settings
- General: site title, tagline, logo, favicon, timezone, pagination.
- SEO: default title template, default description, robots settings, sitemap settings.
- API: TMDB key stored server-side and masked in UI.
- Ads: named placement slots; render only administrator-approved snippets.
- Social: configured social profile URLs.
- Integrations: API status and test connection.
- Settings changes are permission-gated and logged.

## 8. Data and integrations

### 8.1 TMDB
- All TMDB requests must be made by the PHP backend.
- API credentials must never be embedded in browser JavaScript or public HTML.
- Admin initiates lookup by TMDB ID or title search.
- Preview returned data before saving; never overwrite manually edited fields without confirmation.
- Store TMDB IDs and attribution/disclaimer information.
- Respect TMDB terms, attribution, rate limits, and image usage requirements.
- TMDB is a metadata source, not proof of rights to distribute or link to a download.

### 8.2 Sitemap
- Include canonical URLs for published, indexable movies, series, and categories.
- Exclude drafts, archived content, noindex pages, and invalid records.
- Support sitemap index if the catalogue grows beyond a practical single-file size.
- Use accurate `lastmod` values.

### 8.3 Link checker
- Run manually or on a scheduled task where hosting supports cron.
- Use conservative timeouts, rate limits, and allowlisted URL schemes.
- Treat 403, 429, geo-blocking, and transient network errors as “unknown/needs review,” not automatically broken.
- Never follow arbitrary redirect chains without limits.
- Store last checked time, HTTP status, and normalized result.

## 9. Non-functional requirements

### Performance
- Server-rendered public pages.
- Database indexes for slug, status/date, category relationships, and search.
- Paginate all large admin/public lists.
- Optimize poster images and set width/height to reduce layout shift.
- Cache settings and theme metadata safely; invalidate cache after changes.
- Avoid loading unnecessary JavaScript on every page.
- Target good Core Web Vitals on representative low-end mobile devices; actual results must be measured after deployment.

### Security
- Prepared statements for all database queries.
- Contextual output escaping.
- CSRF protection for state-changing requests.
- Authorization checks on every admin route/action.
- Secure session configuration and login throttling.
- File upload MIME/content validation, size limits, randomized filenames, and storage outside executable paths where possible.
- Restrict upload extensions and never execute uploaded files.
- Content Security Policy and security headers where compatible.
- Protect secrets and backups from public access.
- Validate outbound URLs and prevent SSRF in link checker/TMDB proxy features.
- Log security-relevant events without logging passwords, API keys, or full sensitive tokens.

### Reliability and maintainability
- Centralized error handling and structured logs.
- Database migrations/versioned schema changes.
- Automated backup instructions and restore test.
- Theme/plugin compatibility metadata.
- No direct SQL in theme templates.
- No core-file edits required for normal theme/plugin extension.

### Accessibility and responsive behavior
- Keyboard-operable navigation and dialogs.
- Visible focus indicators.
- Semantic headings and form labels.
- Adequate contrast.
- Responsive layouts for mobile, tablet, and desktop.
- Respect reduced-motion preference.

## 10. Acceptance criteria

The MVP is accepted when:
1. An unauthenticated visitor cannot access any admin route or action.
2. Super Admin can create an Admin and Editor and assign permissions.
3. Admin can create, edit, publish, unpublish, and archive a movie.
4. Admin can create a series with seasons and episodes.
5. A series detail page displays seasons/episodes in the correct order.
6. Admin can attach multiple watch links and authorized download links to a title or episode.
7. Unsafe URL schemes are rejected server-side.
8. Public pages display only published, non-archived content.
9. Search and filters return correct results and preserve pagination state.
10. A visitor can submit a link report and an authorized admin can resolve/dismiss it.
11. Important admin actions are recorded in activity logs.
12. TMDB API credentials do not appear in browser source or network calls to third-party endpoints.
13. Sitemap contains only eligible canonical URLs.
14. Theme activation can be rolled back to the fallback theme.
15. Plugin activation failures do not leave the CMS inaccessible.
16. Upload validation rejects disallowed file types and oversized files.
17. CSRF, authentication, authorization, and session checks pass the security test plan.
18. The site works without JavaScript for core navigation, search submission, and content viewing.

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Unauthorized copyrighted downloads | Require authorization confirmation/reference; moderation and takedown process |
| Unsafe plugin code | Trusted local installation only, manifest validation, backup and rollback |
| TMDB outage/rate limits | Server-side integration, caching, graceful error states |
| Shared-hosting limitations | Avoid long-running jobs; use cron where available; provide manual actions |
| Broken external links | Reports, cautious link checker, last-checked metadata |
| Search performance at scale | Proper indexes; measure before adopting a dedicated search engine |
| Data loss | Scheduled backups and restore drills |
| Scope creep | Deliver P0 first; defer P1/P2 features |

## 12. Open decisions

These require confirmation before implementation if they materially affect the design:
- Final product name/domain and branding.
- Whether content fields must be multilingual in the first release or only UI labels.
- Which countries/regions should be shown as availability metadata.
- Whether public visitor reports should collect an optional email address.
- Whether ads are needed in the first release and which providers are permitted.
- Whether CSV import/export is P1 or P2.
- Exact hosting PHP version/extensions and whether cron is available.

## 13. Definition of done

A feature is done only when its database migration, server-side validation, authorization, error handling, UI states, responsive behavior, automated/manual tests, and documentation are complete. A visually complete screen alone is not a completed feature.
