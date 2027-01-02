# Backup, move and server checks

For 2.x and 3.x, Linux shell. Change: `SITE`, `OUT`, `BASE`, the database name.

Command line recipes for a MODX Revolution site. Replace the example paths and database name. For a major upgrade follow [migration](versions.md).

## Back up database and files together

Keep credentials in a file with mode 600, not on the command line:

```ini
[client]
user=modx_backup
password="change-me"
```

```bash
set -euo pipefail
umask 077
SITE=/var/www/example
OUT=/var/backups/example/$(date +%Y%m%d-%H%M%S)
mkdir -p "$OUT"
mysqldump --defaults-extra-file=/root/.modx-backup.cnf --single-transaction --quick \
  --routines --default-character-set=utf8mb4 modx_db | gzip > "$OUT/db.sql.gz"
tar -czf "$OUT/files.tar.gz" --exclude='./core/cache/*' -C "$SITE" .
```

`--defaults-extra-file` must be the first option. Add core, assets or media directories that live outside `$SITE`. Keep backups outside the web root and copy them to another machine.

`--single-transaction` gives a consistent dump for InnoDB only. Old sites and some extras may use MyISAM: stop writes during the dump. Stop uploads and edits too when files must match the database. A backup is proven only by a test restore.

## Move to another path or domain

1. In `core/config/config.inc.php` update the database values, `$http_host` and all `*_path` and `*_url` variables.
2. Update `MODX_CORE_PATH` in `config.core.php` in the site root, `manager/` and `connectors/`.
3. Delete the contents of `core/cache/`.
4. Check `site_url`, `base_url` and `http_host` in context settings, media source paths, static element paths, `RewriteBase` in `.htaccess`, `robots.txt`, cron jobs and absolute URLs in content: [replace script](../php/find-replace.md).

For steps 1 and 2, from the site root. Then check the database values by eye:

```bash
sed -i 's#/old/path#/new/path#g; s#old\.tld#new.tld#g' config.core.php manager/config.core.php \
  connectors/config.core.php core/config/config.inc.php
```

On staging, require a password, block indexing and point SMTP at a test server. Turning SMTP off is not enough: PHP `mail()` may still send. Disable cron jobs and payment callbacks.

## Check the server before install or upgrade

Take requirements from the target release. Setup in 3.0.5 requires PHP 7.2.5 or later, and 2.8.8 requires 5.3.3. Extras may need more. `composer.json` in 3.x lists the extensions, including `curl`, `gd`, `json`, `dom`, `pdo` and `zlib`.

Run `php -v` and `php -m`, then compare with the web PHP, which is often a different build. Check it in the hosting panel or in MODX system info.

The PHP user must be able to write `core/cache/`, `core/export/`, `core/packages/` and upload directories. Typical modes are 755 for directories and 644 for files, with correct ownership. Never use 777.

## Check PHP syntax

Run with the PHP version of the site. A nonzero exit status means at least one file failed.

```bash
find core/components/mypackage -name '*.php' -print0 | xargs -0 -r -n1 php -l
echo "exit: $?"
```

PowerShell:

```powershell
$failed = 0
Get-ChildItem core\components\mypackage -Recurse -Filter *.php | ForEach-Object {
    php -l $_.FullName
    if ($LASTEXITCODE -ne 0) { $failed++ }
}
"failed: $failed"
```

## Warm the cache after a deploy

Only for your own site. This requests sitemap pages one at a time. It expects a plain sitemap, not a sitemap index.

```bash
BASE=https://www.example.com
curl -fsS "$BASE/sitemap.xml" | grep -o '<loc>[^<]*</loc>' \
  | sed -e 's/<[^>]*>//g' -e 's/&amp;/\&/g' |
while read -r url; do
  case "$url" in "$BASE"/*) ;; *) continue ;; esac
  curl -sS -o /dev/null -w '%{http_code} %{url_effective}\n' "$url"
  sleep 1
done
```

## Test

Restore the backup into an empty directory and database. Log in to the Manager, open key pages and read the MODX log. For cache timing see [performance](../php/xpdo.md).
