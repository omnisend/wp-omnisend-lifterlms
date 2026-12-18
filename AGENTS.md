# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

WordPress add-on plugin integrating LifterLMS with Omnisend via the core Omnisend plugin's `Omnisend\SDK\V1` PHP SDK.

## Repository Layout

- `omnisend-for-lifterlms/`: Distributable WordPress plugin directory
  - `class-omnisend-lifterlmsaddon.php`: Plugin header and bootstrap
  - `includes/Cron/`: Scheduled synchronization tasks
  - `includes/Mapper/`: Data mapping to Omnisend SDK models
  - `includes/Service/`: Integration and sync services
  - `includes/Validator/`: Input and state validation
  - `css/`: Admin styles
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets
- `phpcs.xml`: PHPCS ruleset based on WordPress Coding Standards

## Commands

Run from the repository root:

- Install dev dependencies: `composer install`
- Lint PHP: `./vendor/bin/phpcs -s omnisend-for-lifterlms`
- Auto-fix PHP style: `./vendor/bin/phpcbf omnisend-for-lifterlms`
- Validate Composer files: `composer validate --strict`

## Conventions and Gotchas

- Maintain PHP 7.4+ and WordPress 4.7+ compatibility.
- `./lint.sh` runs `composer update`, which can modify `composer.lock`. Prefer running `./vendor/bin/phpcs` directly after `composer install`, or revert unintended `composer.lock` changes.
- Always guard calls to the core Omnisend plugin (`Omnisend\SDK\V1\Omnisend`) and LifterLMS so the site does not fatal if either dependency is inactive or disconnected.
- Follow WordPress security practices: sanitize inputs, escape outputs, verify nonces and capabilities.
- Keep changes focused and minimal. Never commit secrets or credentials.
