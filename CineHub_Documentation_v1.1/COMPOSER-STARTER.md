# Composer starter configuration (CineHub v1.1)

This is a setup reference, not a substitute for checking the PHP version and extensions on the production host.

Run from the project root:

```bash
composer require symfony/routing symfony/http-foundation symfony/validator
```

Example PSR-4 mapping to merge into `composer.json`:

```json
{
  "autoload": {
    "psr-4": {
      "CineHub\\App\\": "app/",
      "CineHub\\Core\\": "core/"
    }
  }
}
```

Then run:

```bash
composer dump-autoload
composer check-platform-reqs
```

Commit both `composer.json` and `composer.lock`. Deploy the `vendor/` directory or run Composer on the server if supported. Do not manually edit `vendor/`. Keep Symfony component versions on compatible release lines and select versions compatible with the target hosting PHP version.
