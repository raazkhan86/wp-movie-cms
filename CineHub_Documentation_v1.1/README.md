# CineHub Custom Movie CMS — Documentation Package

**Documentation version:** 1.1  
**Project approach:** Custom PHP MVC with a modular theme/plugin system; not WordPress and not the full Symfony Framework.

## Documents

1. `PRD.md` — product requirements, scope, roles, and functional behavior.
2. `TECHNICAL-ARCHITECTURE.md` — custom MVC structure, Composer/PSR-4, Symfony component integration, security, and AI development rules.
3. `DATABASE-API-INTEGRATIONS.md` — database model, constraints, APIs, and integration rules.
4. `UI-UX-THEME-PLUGIN-QA.md` — public/admin UI, responsive CSS, themes, plugins, QA, and deployment.

## Approved technology direction (v1.1)

- PHP + Composer + PSR-4 namespaces/classes.
- Symfony Components only: `symfony/routing`, `symfony/http-foundation`, and `symfony/validator`.
- PDO + MySQL/MariaDB.
- Server-rendered PHP views; Alpine.js for small reactive controls; Vanilla JS for simple browser behaviors.
- CSS Grid for catalogue/dashboard layouts and Flexbox for alignment/navigation.
- Select the Symfony component release line only after confirming the PHP version and extensions supported by the target cPanel hosting. Commit `composer.lock` and verify with `composer check-platform-reqs`.

The Symfony components provide focused building blocks. CineHub retains its own controllers, models, services, views, authorization, middleware, themes, and plugins. Do not install the full Symfony Framework for this plan.

## Important content policy

The CMS stores metadata and external destinations. Only publish download destinations when the operator has the legal right or authorization to distribute the linked content. The application should not host or proxy copyrighted video files by default.

