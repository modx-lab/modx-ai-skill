# Web server and PHP setup

For 2.x and 3.x. Change: `example.com`, `root`, certificates, the PHP-FPM socket, upload folders.

## nginx

```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://example.com$request_uri;
}
server {
    listen 443 ssl;
    server_name www.example.com; # plus certificate lines
    return 301 https://example.com$request_uri;
}
server {
    listen 443 ssl;
    server_name example.com; # plus certificate lines
    root /var/www/site;
    index index.php;
    client_max_body_size 32M;

    location ^~ /core/ { return 404; }
    location ^~ /setup/ { return 404; } # remove while installing
    location ~ /\.(?!well-known)|/config\.core\.php$ { return 404; }
    location ~* ^/assets/(uploads|images|files)/.*\.(php\d?|phtml|phar)$ { return 404; } # your upload folders
    location / { try_files $uri $uri/ @modx; }
    location @modx { rewrite ^/(.*)$ /index.php?q=$1 last; }
    location ~* \.(css|js|png|jpe?g|gif|webp|avif|svg|ico|woff2)$ {
        try_files $uri @modx;
        expires 30d;
    }
    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/run/php/php-fpm.sock;
    }
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options SAMEORIGIN always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;
}
```

The Manager needs same-origin frames and inline scripts: no `DENY`, no strict CSP on it. Add HSTS only after HTTPS works everywhere.

## Apache

Rename `ht.access` to `.htaccess` and `core/ht.access` to `core/.htaccess`; `mod_rewrite` and `AllowOverride All` are needed. For one host on HTTPS, put this before the friendly URL block:

```apache
RewriteCond %{HTTPS} !=on [OR]
RewriteCond %{HTTP_HOST} !^example\.com$ [NC]
RewriteRule ^ https://example.com%{REQUEST_URI} [L,R=301]
```

WebP, fonts, cache headers, bots: [assets](assets.md).

## Subfolder `/shop/`

- Apache: `RewriteBase /shop/`.
- nginx: `location /shop/ { try_files $uri $uri/ @shop; }`, rewrite to `/shop/index.php?q=$1`, prefix the deny rules.
- `config.inc.php`: base, Manager, connectors and assets URLs start with `/shop/`. Check `base_url` in context settings.

## Behind a proxy or CDN

MODX builds `site_url` from `$_SERVER['HTTPS']` (or `https_port`) and the `Host` header. If TLS ends at the proxy, set `fastcgi_param HTTPS on;`, or in Apache `SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on`, and redirect on that header instead of `%{HTTPS}`. Otherwise links are `http` and redirects loop.

To fix the values, add `site_url` (`https://example.com/`), `url_scheme` and `http_host` context settings. Reject unknown hosts with a default server block.

## PHP

| Setting | Value |
| --- | --- |
| `memory_limit` | 256M |
| `upload_max_filesize`, `post_max_size` | 32M or more; also raise MODX `upload_maxsize` |
| `max_input_vars` | 5000, for large forms |
| `date.timezone` | the site zone |
| `opcache.validate_timestamps` | 1; MODX writes cache as PHP. If 0, reload PHP-FPM after changes |

## Permissions

Run PHP-FPM as the owner of the files. Directories 755, files 644, never 777. Set `new_folder_permissions` 0755 and `new_file_permissions` 0644 (0775 and 0664 for a shared group).

## Cron

Run [console scripts](../php/console.md) as the site user, without overlap:

```bash
*/15 * * * * flock -n /tmp/job.lock php /var/www/scripts/job.php >> /var/www/logs/job.log 2>&1
```

## Common mistakes

- Redirecting HTTP → HTTPS → other host: go to the final URL in one 301.
- Blocking PHP in all of `/assets/`: extras keep connectors in `assets/components/`, so AJAX and grids stop.
- Apache rewrite without `QSA`: query parameters vanish. nginx adds them by itself.
- `add_header` inside a `location` drops the server-level headers there.

## Check

```bash
nginx -t
curl -sI http://www.example.com/page?a=1   # one 301 to https://example.com/page?a=1
curl -sI https://example.com/core/docs/changelog.txt   # 404 (403 on Apache)
curl -sI https://example.com/no-such-page   # 404
```
