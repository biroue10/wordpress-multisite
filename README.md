# wordpress-multisite

Activate and configure WordPress Multisite on RHEL — host multiple sites from a single WordPress installation. Built as part of my [syseng-journey](https://github.com/biroue10/syseng-journey) — a hands-on path from Service Desk to Junior Systems Administrator.

---

## What is WordPress Multisite?

WordPress Multisite is a feature that allows you to run a network of independent sites from a single WordPress installation. Each site has its own content, theme, and plugins — but they share the same WordPress core files and database server.

**Architecture:**
```
Single WordPress installation at /var/www/monsite
        │
        ├── / → Main site (Biroue Lab)
        ├── /myblog/ → Biroue Blog
        ├── /shop/ → Biroue Shop
        └── /dev/ → Biroue Dev
```

This is the foundation of WordPress.com — millions of sites running on the same infrastructure.

---

## Stack

- RHEL 10
- Nginx
- PHP-FPM 8.3
- MariaDB
- WordPress 6.x Multisite (subdirectory mode)

---

## Setup

### 1. Enable Multisite in wp-config.php

Add above `/* That's all, stop editing! */`:

```php
define('WP_ALLOW_MULTISITE', true);
```

### 2. Deactivate all plugins

```bash
sudo /usr/local/bin/wp plugin deactivate --all --path=/var/www/monsite --allow-root
```

### 3. Run the Network installer

Go to `http://<server-ip>/wp-admin/network.php`, choose **Sub-directories**, fill in the network title and admin email, click **Install**.

WordPress generates the configuration — add it to `wp-config.php`:

```php
define( 'MULTISITE', true );
define( 'SUBDOMAIN_INSTALL', false );
define( 'DOMAIN_CURRENT_SITE', '<server-ip>' );
define( 'PATH_CURRENT_SITE', '/' );
define( 'SITE_ID_CURRENT_SITE', 1 );
define( 'BLOG_ID_CURRENT_SITE', 1 );
```

### 4. Configure Nginx for Multisite

Replace the `location /` block in your Nginx config:

```nginx
location / {
    try_files $uri $uri/ /index.php?$args;
}

if (!-e $request_filename) {
    rewrite /wp-admin$ $scheme://$host$uri/ permanent;
    rewrite ^(/[^/]+)?(/wp-.*) $2 last;
    rewrite ^(/[^/]+)?(/.*\.php) $2 last;
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### 5. Create sub-sites

Go to `Network Admin → Sites → Add New`:

| Site Address | Title |
|-------------|-------|
| myblog | Biroue Blog |
| shop | Biroue Shop |
| dev | Biroue Dev |

### 6. Reactivate plugins

```bash
sudo /usr/local/bin/wp plugin activate --all --path=/var/www/monsite --allow-root
```

---

## Verify

```bash
curl -s -o /dev/null -w "myblog: %{http_code}\n" http://<server-ip>/myblog/
curl -s -o /dev/null -w "shop:   %{http_code}\n" http://<server-ip>/shop/
curl -s -o /dev/null -w "dev:    %{http_code}\n" http://<server-ip>/dev/
```

Expected: `200` for all three.

---

## Key Concepts

**Subdirectory vs Subdomain**

| Mode | URL | Requires |
|------|-----|---------|
| Subdirectory | site.com/blog/ | Nothing extra |
| Subdomain | blog.site.com | Wildcard DNS record |

Subdirectory is simpler for local/lab environments. Subdomain is used in production with a real domain (WordPress.com style).

**Network Admin vs Site Admin**

| Level | Access | URL |
|-------|--------|-----|
| Network Admin | Manages all sites, installs plugins/themes network-wide | /wp-admin/network/ |
| Site Admin | Manages one site only | /wp-admin/ |

**Network-activated plugins**

When a plugin is activated at the network level, it applies to all sites automatically. Individual site admins cannot deactivate it. This is how WordPress.com enforces security plugins across all hosted sites.

---

## Part of

[biroue10/syseng-journey](https://github.com/biroue10/syseng-journey) — documenting my path from Service Desk Analyst to Junior Systems Administrator.
