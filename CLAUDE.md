# Shopware 6 Playground (Applicant Assessment)

> Bootstrap skeleton for a Shopware 6 plugin development coding assessment. Running `make init` downloads and installs a full Shopware 6.5 production environment via `composer create-project shopware/production`. The actual Shopware codebase is not committed — it is generated locally.

## Tech Stack

- PHP 8.2 (Flagbit container image `ghcr.io/flagbit/shopware/6.5/php-fpm/8.2/development:0.2.0`)
- Shopware 6.5 (installed via `composer create-project shopware/production`)
- MySQL 8.0.25
- Nginx (`ghcr.io/flagbit/shopware/6.4/nginx/production:0.1.1`)
- Elasticsearch 7.17.3 (disabled by default, `SHOPWARE_ES_ENABLED=0`)
- Mailhog v1.0.0 (SMTP testing at `http://localhost:8025`)
- Docker Compose for local orchestration

## Repository Structure

Before `make init` only three files exist:

```
Makefile            # All build/dev orchestration
docker-compose.yml  # Five service definitions
README.md           # Assessment task description
```

After `make init`, the full Shopware 6 production layout is added (e.g. `src/`, `bin/`, `config/`, `vendor/`). Custom plugin code goes under `custom/plugins/<PluginName>/`.

## Local Development

**Prerequisites:** Docker, docker-compose

**Bootstrap (first time only):**
```bash
make init
```
This runs: download Shopware production template → start containers → install dependencies → wait for MySQL → system setup → system install → build JS → activate theme → generate demo data.

**After bootstrap:**
```bash
make start    # Build images and start containers
make stop     # Stop containers
make down     # Stop containers and remove volumes
make shell    # SSH into php-fpm container
```

**URLs after init:**
- Storefront: `http://localhost:8080`
- Admin panel: `http://localhost:8080/admin` (admin / shopware)
- Mailhog: `http://localhost:8025`

**Database:** `mysql://app:app@mysql:3306/shopware` (root password: `root`)

## Build / Test / Lint

Run commands inside the PHP container (`make shell`) or via `docker-compose exec php-fpm`:

```bash
# Composer
make composer/install-development    # Install all deps (including dev)
make composer/install-production     # Install without dev deps

# Shopware CLI (bin/console)
make shopware/plugin/refresh         # Refresh plugin list
make shopware/plugin/sync            # Sync plugins
make shopware/build/js               # Build Shopware JS/storefront assets
make shopware/theme/activate         # Activate Storefront theme
make shopware/framework/demodata     # Generate demo data
```

For PHPStan, ECS, or php-cs-fixer: add them as Composer scripts to the plugin's `composer.json` and run via `make <script-name>/analyze`.

## Conventions

- **Plugin location:** `custom/plugins/<PluginName>/` following Shopware plugin structure
- **Assessment task:** implement a product-view-tracking plugin without JavaScript:
  - Increment a counter on every product detail page visit
  - CLI command reporting product ID, name, and view count (ordered by views desc)
  - `--start` and `--end` options accepting ISO 8601 dates; validate format and output a user-friendly error if invalid
- PHP code follows PSR-12, `declare(strict_types=1)`, PHPStan level 8+
- Commit style: Conventional Commits (`feat:`, `fix:`, `test:`, etc.)
- When done: open a PR against `main`

## Gotchas / Notes

- `make init` is destructive — it overwrites files by copying from the downloaded `shopware/` subdirectory. Do not re-run it after initialization.
- The `docker-compose.override.yml` is auto-created from `.dist` when not in CI (`$CI` unset).
- Elasticsearch is present in docker-compose but disabled by default; enabling it requires changing `SHOPWARE_ES_ENABLED=1` and related env vars.
- PHP is executed inside the `php-fpm` container via docker-compose; the Makefile auto-detects whether `docker-compose` is available and falls back to native `php` if not.
