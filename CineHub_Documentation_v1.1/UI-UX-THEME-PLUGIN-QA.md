# CineHub — UI/UX, Themes, Plugins, Testing & Deployment Specification

**Version:** 1.1  
**Visual source:** Supplied `CineHub UI Preview (2).html`  
**Functional source:** Custom Movie CMS Master Plan v2.1

## 1. Frontend implementation rules (v1.1)

- **CSS Grid:** catalogue poster grids, admin dashboard cards, and multi-column responsive content layouts.
- **Flexbox:** header/navigation alignment, toolbars, button groups, and horizontal form/control rows.
- **Alpine.js:** narrowly scoped reactive widgets such as repeatable external-link rows, tabs, dropdowns, and modal state.
- **Vanilla JavaScript:** lightweight standalone behaviors that do not need reactive component state, such as copy-to-clipboard enhancement or simple progressive enhancement.
- Keep forms, navigation, search, pagination, and core content usable without JavaScript wherever practical. Avoid duplicate Alpine and Vanilla JS implementations for the same component.

## 2. Design direction

The supplied preview establishes a clean catalogue layout and dark cinema-style admin/public experience. Treat it as the visual baseline, not as proof that all interactions or backend behavior already exist.

Design principles:
- Dark-first visual theme with clear contrast and restrained accent color.
- Poster-led content discovery.
- Consistent spacing, typography, card proportions, and button hierarchy.
- Responsive behavior from mobile to desktop.
- Fast page rendering and minimal frontend dependencies.
- Accessible labels, keyboard navigation, visible focus, and reduced-motion support.

Use CSS Grid for poster catalogues and dashboard/widget layouts; use Flexbox for header/navigation, button groups, and row alignment. CSS custom properties provide theme tokens. Use Alpine.js only for small local reactive controls (for example, tabs, modals, and the external-link repeater); use Vanilla JS for simple independent behaviors. Do not turn the server-rendered site into a SPA or implement the same interaction twice.

## 3. Public screen specifications

### 2.1 Homepage
Preview reference: “CineHub Home”.
- Header: brand/logo, Home, Movies, Web Series, Categories, search.
- Optional genre/category pills.
- Latest Movies & Web Series content grids.
- Card: poster, title, release year, content type, optional rating.
- Pagination.
- Footer: About, Privacy, Contact, social links, external-content disclaimer, API attribution as required.

States:
- Loading (only for optional AJAX areas).
- Empty catalogue.
- No search/filter results.
- Image missing/fallback.
- Pagination boundary.

### 2.2 Movie detail
Preview reference: “Doosra Shehar - CineHub”.
- Breadcrumb or back navigation.
- Poster and title/metadata block.
- Synopsis.
- Trailer action/modal.
- Share action.
- Where to Watch section.
- Authorized Download section only where permitted and explicitly labeled.
- Report link action.
- Similar titles.
- Provider buttons must clearly communicate destination and open safely.

### 2.3 Series detail
- Same visual identity as movie detail.
- Season selector/list.
- Episode rows/cards with number, title, air date/runtime if available.
- External links associated with the correct episode.
- Empty season/episode state.

### 2.4 Archives and search
- Page title and active filter summary.
- Filter controls for genre/category, year, language, and content type.
- Sort selector.
- Responsive grid.
- Pagination preserving filters.
- Search results page works without JavaScript.

### 2.5 Static pages
- About, Privacy Policy, Contact, Terms/Content Policy, and DMCA/Copyright or takedown contact page.
- These pages must be editable/configurable or supplied as templates with editable settings.
- Do not claim that a generic disclaimer makes unauthorized linking lawful.

## 4. Admin screen specifications

The preview contains Admin Dashboard, Add/Edit Title, Categories, Plugins & Settings, Reports, and Themes. Implement these as functional screens, not static mockups.

### 3.1 Admin shell
- Left sidebar navigation and top bar.
- Responsive collapsible navigation on small screens.
- Current user menu and logout.
- Breadcrumbs and page title.
- Success/error feedback after actions.
- Consistent table, form, modal, and pagination components.

### 3.2 Login
- Username/email and password.
- Show/hide password control.
- Validation and generic authentication failure message.
- Rate-limit feedback that does not reveal whether an account exists.
- No public registration link.

### 3.3 Dashboard
- Cards: movies, series, episodes, external links, pending reports.
- Recent titles and recent admin activity.
- Quick actions.
- Avoid charts until meaningful data exists; never fabricate usage metrics.

### 3.4 Add/Edit Title
Fields:
- Title, slug (auto-suggested but editable), synopsis/overview.
- Content type: Movie or Series.
- Release date/year, language, poster, backdrop.
- Rating and rating source (optional).
- Trailer URL.
- Categories/genres.
- Publication status.
- SEO title, description, canonical URL, index/follow flags.
- TMDB lookup/import panel.
- External link repeater.
- For series: manage seasons and episodes in dedicated sub-screens or a structured nested editor.

External link row:
- Provider/server label.
- Type: Watch or Download.
- URL.
- Quality and file size (optional; relevant mainly to authorized downloads).
- Region/availability note.
- Authorization checkbox/reference for download destinations.
- Sort/reorder control.
- Remove action.

Validation display:
- Field-level errors.
- Form-level summary.
- Preserve valid entered values after validation failure.
- Warn before leaving with unsaved changes.

### 3.5 Categories
- Add category form.
- Category table with name, slug, type, item count, edit/delete.
- Warn if category is assigned to content before deletion.

### 3.6 Reports
Preview reference includes Open/Resolved/All. Extend to Open, In Review, Resolved, Dismissed.
- Filters and pagination.
- Report detail with title/episode, destination, reason, description, submitted time.
- Admin note and status update.
- Distinguish visitor-submitted reports from automated link-check results.

### 3.7 Themes
- Theme cards/list with thumbnail, name, version, author, active state.
- Activate action with confirmation.
- Show compatibility errors.
- Keep a fallback default theme.
- Do not permit a theme's preview image/manifest to execute code.

### 3.8 Plugins & Settings
- Plugin list: name, version, description, compatibility, active state.
- Activate/deactivate with confirmation and error reporting.
- No remote install/upload of arbitrary PHP packages in MVP.
- Settings tabs: General, SEO, API Keys, Ads, Social, Integrations.
- Mask API keys; only Super Admin/authorized settings role can reveal or replace them.
- Ads placements should be named and documented; sanitize or restrict snippets and apply CSP policy.

## 5. Responsive behavior

Breakpoints are design tokens, not hard constraints; test actual layouts:
- Small mobile: one/two-column poster grid depending on available width.
- Tablet: two/three/four-column grid.
- Desktop: flexible grid with sensible max content width.
- Admin tables may horizontally scroll or transform into stacked cards on small screens.
- Mobile forms use full-width controls and clear touch targets.
- Navigation must work by keyboard and touch.
- Modals must fit viewport, trap focus appropriately, and close with Escape where safe.

## 6. Design tokens

Use CSS custom properties in the active theme:
```css
:root {
  --color-bg: #0f172a;
  --color-surface: #1e293b;
  --color-surface-raised: #263449;
  --color-text: #f8fafc;
  --color-muted: #94a3b8;
  --color-border: #334155;
  --color-accent: #e11d48;
  --radius-card: 12px;
  --space-unit: 4px;
  --content-max: 1280px;
}
```
These values reflect the original dark palette proposal and may be tuned against the supplied preview. Themes may define their own tokens but must preserve semantic roles and accessible contrast.

## 7. Theme system contract

A theme provides templates and assets only. It must not:
- Run SQL.
- Authenticate users.
- decide permissions.
- alter core routing/security.
- store API secrets.
- bypass output escaping.

Required template contracts:
- `layout.php`
- `home.php`
- `archive.php`
- `single-movie.php`
- `single-series.php`
- `category.php`
- `search.php`
- `page.php`
- `404.php`

The controller supplies a documented view-model shape. Example:
```php
[
  'site' => [...],
  'page' => [...],
  'items' => [...],
  'pagination' => [...],
  'filters' => [...],
]
```
Theme compatibility must be versioned. Theme activation must validate required templates and assets and preserve a fallback theme.

## 8. Plugin system contract

Plugins extend named hooks through a documented API. Initial first-party plugins:
1. `tmdb-importer`: server-side TMDB search/import panel.
2. `auto-sitemap`: generate/update sitemap after eligible content changes.
3. Optional later `link-checker`: scheduled/manual external-link checking.

The original plan also mentioned a `download-timer` plugin. It is **not included in the MVP** because an ad/countdown gate can mislead users, create poor UX, and does not establish authorization to distribute a file. If reconsidered, it must not disguise the destination, bypass provider controls, or make an unauthorized link acceptable.

Plugin rules:
- Local trusted code only in initial release.
- Valid manifest and compatibility declaration.
- Documented hooks and arguments.
- Activation/deactivation lifecycle.
- Error isolation/logging and emergency disable path.
- Plugin cannot override core authorization, CSRF, URL validation, or escaping.
- Plugin code runs inside the PHP process and is not sandboxed; trust and code review are mandatory.

## 9. Content, accessibility, and legal UX

- Clearly distinguish “Watch” from “Authorized download”.
- Display provider name and external destination disclosure.
- Do not imply that CineHub owns or hosts third-party content.
- Provide a visible report/takedown path.
- Provide accurate attribution for TMDB or other data providers according to their terms.
- Do not fabricate IMDb/TMDB ratings, cast, crew, or availability.
- Avoid inaccessible color-only status indicators.
- Provide alt text for posters; decorative images use empty alt.
- All controls have labels and keyboard focus.

## 10. QA test plan

### 9.1 Functional tests
- Home, archives, category, search, movie detail, series detail.
- Draft/published/archived visibility.
- Slug uniqueness and slug change redirect behavior.
- Category assignment and deletion rules.
- Season/episode ordering and uniqueness.
- External links on title and episode.
- Report submission, moderation, status transitions.
- TMDB lookup, preview, partial import, API error handling.
- Theme activation, fallback, rollback.
- Plugin activation/deactivation and failure recovery.
- Sitemap eligibility.

### 9.2 Security tests
- Unauthenticated access to every admin route.
- Role/permission matrix for every action.
- CSRF rejection on all state-changing endpoints.
- SQL injection probes.
- Stored/reflected XSS in title, synopsis, provider name, notes, and settings.
- Unsafe URL schemes.
- SSRF attempts against localhost/private IP/redirect-to-private host.
- Upload MIME spoofing, oversized file, double extension, SVG/script payload, PHP upload.
- Session fixation and session invalidation.
- Login throttling.
- Secret leakage in HTML, JS, logs, errors, and git.
- Direct access to config, storage, backup, and plugin internals.

### 9.3 Compatibility tests
- Latest supported Chrome, Firefox, Safari, Edge.
- Android mobile browser and iOS Safari where available.
- Shared-hosting Apache rewrite behavior.
- PHP version/extensions and MySQL/MariaDB version.
- No-JavaScript fallback for core navigation and forms.

### 9.4 Performance checks
- Test homepage, search, archive, and detail pages with realistic content volume.
- Verify database indexes and query plans.
- Check image dimensions, WebP output, lazy loading, and layout shift.
- Measure server response and Core Web Vitals after deployment.
- Confirm pagination; do not load the entire catalogue in one request.

## 11. Deployment checklist

### Before deployment
- Confirm PHP version and required extensions: PDO MySQL, JSON, fileinfo, GD or Imagick (GD is the original baseline), mbstring, OpenSSL, cURL where needed.
- Confirm MySQL/MariaDB version and `utf8mb4`.
- Configure HTTPS.
- Set production environment and disable public error display.
- Create database user with least privileges.
- Store secrets outside public web root.
- Set directory/file permissions minimally.
- Configure uploads directory as non-executable.
- Apply migrations and create the first Super Admin securely.
- Configure base URL, timezone, site identity, and TMDB credential.
- Test `.htaccess` rewrites and 404 handling.

### After deployment
- Verify public and admin routes.
- Verify login/logout and role permissions.
- Verify upload and WebP conversion.
- Verify sitemap and robots.txt.
- Verify theme fallback.
- Verify report submission and moderation.
- Verify backups and perform a restore test.
- Configure cron only for tasks that require it.
- Monitor logs and disk usage.
- Keep PHP, database, and server software patched.

## 12. Suggested implementation phases

**Phase 1 — Core foundation**
- Project bootstrap, config, database, migrations, router, request/response, error handling.
- Admin RBAC, login/logout, CSRF, sessions, logger.
- Smoke tests and secure installation flow.

**Phase 2 — Content and admin**
- Titles, categories, seasons, episodes, external links.
- Dashboard, content forms/lists, reports, activity logs, settings.
- Server-side validation and permission matrix.

**Phase 3 — Public theme**
- Homepage, archives, search, movie/series detail, responsive design.
- SEO metadata, canonical URLs, JSON-LD, sitemap endpoint.
- Accessibility and no-JS core behavior.

**Phase 4 — Modules and integrations**
- Theme manager and fallback.
- Plugin manager and hooks.
- TMDB importer and sitemap plugin.
- Link checker after SSRF protections are tested.

**Phase 5 — QA and launch**
- Security, functional, compatibility, and performance testing.
- Backup/restore test.
- Production deployment and monitoring.

Do not commit to the original 20-day estimate as a delivery promise. A realistic schedule depends on developer experience, hosting constraints, design iteration, and test coverage. Deliver phase by phase with acceptance checks.
