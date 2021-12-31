### Basic installation :

1. **Download** and unzip or **clone** the project. Say it has been copied in `thor/`,
2. Go to `thor/` in a terminal and type `composer update` to **install dependencies**,
3. **Set configuration** in`thor/app/res/config/config.yml`.

### Database installation :

4. **Initialize the database** :
    * **Create the database** or retrieve DB infos,
    * **edit** `thor/app/res/config/database.yml`, then :
    * **run** `php thor/bin/thor.php core/setup` in a terminal.

### If you use Thor as a web application :

5. **Create a virtualhost** which has `thor/web/` as *DocumentRoot*,
6. **Edit permissions** : 
    * `thor/var/cache` and `thor/var/logs` have to be writable for the user who runs **PHP** (usually `www-data`),
    * `thor/web` readable for the user who runs **PHP** (usually `www-data`),
    * `thor/res/static/permissions.yml` has to be writable for the user who runs **PHP** (usually `www-data`) if you want to manage permissions from the web app,
7. **Download** and copy **web vendors** :
    * Fontawesome `all.min.js` in `thor/web/assets/fontawesome/js/all.min.js`,
    * `bootstrap.min.js` in `thor/web/assets/bootstrap/js/bootstrap.min.js`,
    * `bootstrap.min.css` in `thor/web/assets/bootstrap/css/bootstrap.min.css`.
