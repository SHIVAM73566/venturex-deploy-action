## VentureX ERP & CRM Deploy — v1.3.0

Automated production deployment GitHub Action for VentureX ERP & CRM on Ubuntu 22.04 / 24.04.

This release provisions Nginx, PHP 8.4, MySQL, Node.js 22, queue worker, scheduler, Laravel migrations and optional HTTPS via Let's Encrypt. It never prints credentials and never creates a default administrator account.

### Quick start

```yaml
name: Deploy VentureX ERP

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy VentureX ERP
        uses: SHIVAM73566/venturex-deploy-action@v1.3.0
        with:
          server-host: ${{ secrets.SERVER_HOST }}
          server-user: ${{ secrets.SERVER_USER }}
          server-key: ${{ secrets.SERVER_KEY }}
          server-port: '22'
          domain: ${{ secrets.DOMAIN }}
          ssl-email: ${{ secrets.SSL_EMAIL }}
          db-name: venturex_erp
          db-user: venturex_user
          db-password: ${{ secrets.DB_PASSWORD }}
          install-path: /var/www/venturex
          php-version: '8.4'
          app-env: production
          run-seeders: 'false'
          known-hosts: ${{ secrets.KNOWN_HOSTS }}
```

Pin to a full commit SHA instead of a moving tag for reproducible production deployments.

### Required secrets

`SERVER_HOST`, `SERVER_KEY`, `DOMAIN`, `DB_PASSWORD`. Optional: `SERVER_USER`, `SSL_EMAIL`, `KNOWN_HOSTS`.

### Verification

The `v1.3.0` tag has a published GitHub Release and the CI workflow is active. Live deployment remains an operator action: supply secrets only through GitHub Secrets and never echo them in workflow logs.

### Correction note

These notes replace an earlier release body that referenced a non-current version and obsolete input names (`host`, `username`, `key`). The authoritative input names are those in `action.yml` and the README: `server-host`, `server-user`, `server-key`, `server-port`, `domain`, `ssl-email`, `db-name`, `db-user`, `db-password`, `install-path`, `php-version`, `app-env`, `run-seeders`, `known-hosts`.
