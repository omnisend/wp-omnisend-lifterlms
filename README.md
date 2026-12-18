# Omnisend for LifterLMS Add-On

WordPress add-on plugin that syncs LifterLMS contacts, new subscribers, courses, and membership levels to [Omnisend](https://www.omnisend.com/) for email and SMS marketing.

WordPress.org plugin: https://wordpress.org/plugins/omnisend-for-lifterlms-add-on/

## Requirements

- WordPress 4.7 or later
- PHP 7.4 or later
- [LifterLMS](https://wordpress.org/plugins/lifterlms/)
- [Omnisend](https://wordpress.org/plugins/omnisend/) plugin (installed, active, and connected)

## Repository Structure

- `omnisend-for-lifterlms/`: Distributable plugin source
  - `class-omnisend-lifterlmsaddon.php`: Plugin bootstrap entrypoint
  - `includes/`: Cron jobs, mappers, services, and validators
  - `css/`: Admin stylesheet
  - `readme.txt`: WordPress.org plugin readme and changelog
- `.wordpress-org/`: WordPress.org directory assets

## Development

### PHP Linting

PHP code follows [WordPress Coding Standards](https://github.com/WordPress/WordPress-Coding-Standards) configured in `phpcs.xml`.

```shell
composer install
./vendor/bin/phpcs -s omnisend-for-lifterlms
```

To auto-fix coding standard issues:

```shell
./vendor/bin/phpcbf omnisend-for-lifterlms
```

You can also run `./lint.sh check` or `./lint.sh fix`.

## License

GPLv3 or later. See `omnisend-for-lifterlms/readme.txt` for details.
