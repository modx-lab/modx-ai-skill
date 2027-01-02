# WebP, fonts, cache headers and bots

For 2.x and 3.x, Apache and nginx. Change: bot names, cache times, upload folders. Base config: [web server](web-server.md).

## Serve WebP in place of JPG and PNG

The page keeps `photo.jpg`; a browser that accepts WebP gets `photo.jpg.webp` if the file exists. Keep the old extension in the name: with `photo.webp`, `photo.jpg` and `photo.png` would share one file.

Create the files, and run it again after uploads (cron):

```bash
find assets/images -type f \( -iname '*.jpg' -o -iname '*.jpeg' -o -iname '*.png' \) -print0 |
while IFS= read -r -d '' f; do
  [ "$f.webp" -nt "$f" ] || cwebp -quiet -q 80 "$f" -o "$f.webp"
done
```

Apache, in `.htaccess` before the friendly URL block:

```apache
AddType image/webp .webp
RewriteCond %{HTTP_ACCEPT} image/webp
RewriteCond %{REQUEST_FILENAME}.webp -f
RewriteRule \.(jpe?g|png)$ %{REQUEST_URI}.webp [NC,L]
<IfModule mod_headers.c>
    <FilesMatch "\.(?i:jpe?g|png)(\.webp)?$">
        Header merge Vary Accept
    </FilesMatch>
</IfModule>
```

nginx, `map` in `http`, `location` above the general static one:

```nginx
map $http_accept $webp {
    default "";
    "~image/webp" ".webp";
}
location ~* \.(jpe?g|png)$ {
    add_header Vary Accept;
    add_header X-Content-Type-Options nosniff always;
    expires 30d;
    try_files $uri$webp $uri @modx;
}
```

Without `Vary: Accept` a proxy gives WebP to everyone. Some CDNs ignore it: check theirs. For new templates [image_thumb](../php/files.md) makes resized WebP without server rules.

## Fonts from another domain

Needed only when the font URL has a different host, such as a CDN or subdomain.

```apache
<FilesMatch "\.(woff2?|ttf|otf)$">
    Header set Access-Control-Allow-Origin "*"
</FilesMatch>
```

Do not send `*` for the whole site or for AJAX. Plain `<img>` needs no CORS.

## Compression and cache, Apache

```apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css text/plain text/xml application/javascript text/javascript application/json application/xml image/svg+xml
</IfModule>
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType text/javascript "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 month"
    ExpiresByType image/png "access plus 1 month"
    ExpiresByType image/webp "access plus 1 month"
    ExpiresByType font/woff2 "access plus 1 year"
</IfModule>
```

- A year for CSS and JS is safe only with [asset_version](../templates/template-tricks.md). Otherwise use a week.
- No `ExpiresDefault`: it also caches pages and AJAX answers.
- `php_flag` and `php_value` in `.htaccess` give a 500 error under PHP-FPM. Use `.user.ini` or the pool.

## Block heavy bots

```apache
RewriteCond %{HTTP_USER_AGENT} (MJ12bot|BLEXBot|AhrefsBot|SemrushBot|serpstatbot) [NC]
RewriteRule ^ - [F]
```

nginx, in `server`:

```nginx
if ($http_user_agent ~* (MJ12bot|BLEXBot|AhrefsBot|SemrushBot|serpstatbot)) { return 403; }
```

- Lists copied from the web often hold `YandexBot`, `bingbot`, `Baiduspider` or `Slurp`. Blocking them removes the site from search.
- Ask the owner first: their SEO service may use one of these bots.
- User-Agent is easy to fake, so this saves load and is not protection.

## Check

```bash
curl -sI -H 'Accept: image/webp' https://example.com/assets/images/photo.jpg   # image/webp, Vary: Accept
curl -sI https://example.com/assets/images/photo.jpg   # image/jpeg
curl -sI -A MJ12bot https://example.com/      # 403
curl -sI -A bingbot https://example.com/      # 200
```
