# MediaWiki

Runs the Docker Official Image `mediawiki:1.47.0` (MediaWiki 1.47 LTS,
Apache + PHP, port 80) with MariaDB 11.8 in-stack. Uploaded images
persist in the `mediawiki-images` volume.

## First run: web installer (open to the first visitor)

MediaWiki is configured through its **web installer, which is open to
whoever visits the domain first** — there is no login in front of it.
Open the site **immediately after deploying, before sharing the URL**
(the placeholder page links straight to the installer at
`/mw-config/`), and complete the installer so you become the
administrator. Database
settings to enter in the installer:

- Database type: MariaDB / MySQL
- Database host: `mediawiki-mariadb`
- Database name: `mediawiki`
- Database username: `mediawiki`
- Database password: the generated `db_password` value in the stack
  environment

Create the administrator account in the installer when asked.

## Required step: mount `LocalSettings.php`

At the end of the installer, MediaWiki generates a `LocalSettings.php`
file and offers it for **download**. This file holds the whole wiki
configuration (database credentials, secret key, site name, admin
settings), and the container filesystem does not persist it — **without
this step the configuration is lost on the next redeploy and the
installer reappears**. Do this right after the installer finishes:

1. Download `LocalSettings.php` from the installer's final page.
2. In Dokploy, open this stack and go to **Mounts**. The template
   already ships a `LocalSettings.php` **file mount** (a placeholder
   page that points at the installer, wired into the compose file as
   `../files/LocalSettings.php:/var/www/html/LocalSettings.php`).
   Edit that mount and replace its entire content with the full
   contents of the downloaded file.
3. **Redeploy** the stack.
4. Open the domain again — you should see your wiki's Main Page, not
   the installer. Log in with the administrator account you created.

Keep a copy of `LocalSettings.php` somewhere safe: it contains the
database password and the wiki's secret key, and every configuration
change below is made by editing this file mount and redeploying.

## Default permissions: public editing — lock it down

Out of the box MediaWiki is a **public wiki**: anyone can create an
account, and **anonymous visitors can edit pages without logging in**
(their IP address is shown publicly in the page history). That is the
upstream default, not a misconfiguration — but for a private or
team wiki you almost certainly want to turn it off. Append the
following to the `LocalSettings.php` file mount, then redeploy:

```php
# No anonymous editing, no public account creation.
# Existing accounts (including the admin) keep working; the admin can
# still create accounts for other people via Special:CreateAccount.
$wgGroupPermissions['*']['edit'] = false;
$wgGroupPermissions['*']['createaccount'] = false;
$wgGroupPermissions['sysop']['createaccount'] = true;
```

To make the wiki fully private (login required even to read), also add:

```php
$wgGroupPermissions['*']['read'] = false;
```

Note that with `read` disabled, some special pages and the API require
login too, which is the intended behaviour for a private wiki.
