Getting Backbone Boilerplate to work with the Apache2 web server is not complicated at all.  Once you have configured your main apache configuration to point to your web application, you will need to include an `.htaccess` file.  This files contains the necessary redirection for using the HTML5 History API (pushState) and the release distribution assets.

The `.htaccess` file should live in the root of your project and look something like this:

``` apache
Options +FollowSymlinks
RewriteEngine on

# Map resources to release distribution
RewriteRule ^app/(.*)$ dist/release/$1 [NC,L]
RewriteRule ^assets/js/libs/(.*)$ dist/release/$1 [NC,L]
RewriteRule ^assets/css/(.*)$ dist/release/$1 [NC,L]

# These conditions ensure that the file does not exist, the directory does not
# exist, and that the current request URI is not the index.
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_URI} !index

# Redirect remaining requests to the index.html file
RewriteRule (.*) index.html [NC,L]
```