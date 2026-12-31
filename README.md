# Divengine PHP Functions

A collection of standalone functions designed to enhance PHP and JavaScript capabilities, providing common utilities without external dependencies. Part of the divengine\* ecosystem, these functions offer atomic solutions that PHP & JS lacks natively.

## PHP

### Install

```shell
composer require divengine/functions
```

### Upgrade

```shell
composer update
```

### Usage

```php
<?php
use divengine\string;

echo string(1);
```

### JavaScript

### Install

```shell
npm install @divengine/functions
```

### Upgrade

```shell
npm update
```

### Usage

```javascript
import { string } from '@divengine/functions';

console.log(string(1));
```

## Documentation

For more information visit [Divengine Open Source](https://divengine.org)

## Development

Pull requests to `main` run the PHP unit tests (PHPUnit) and PHPStan in GitHub Actions; both must pass to merge. The JavaScript functions have their own tests (Jest), run with `npm test`.

```bash
composer install
vendor/bin/phpunit
vendor/bin/phpstan analyse -c phpstan.neon
```

## Releases

A release is a pull request that sets the new `version` in `composer.json` (and the `@version` tag in `src/functions.php`) and adds its release note, `releases/v<version>.md`. When it is merged into `main`, GitHub Actions publishes the GitHub release `v<version>` with that note and the source archive. See [releases](releases/README.md).
