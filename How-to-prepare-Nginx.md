How to prepare Nginx
====================

Example configuration for `www.example.com` to support http-01 challenge:

    server {
      listen 80;
      root /var/www/example;
      server_name www.example.com;
      if ($request_uri !~ ^/\.well-known/acme-challenge/.*$) {
        return 301 https://www.example.com$request_uri;
      }
    }

    server {
      listen 443 ssl;
      root /var/www/example;
      server_name www.example.com;
      ssl_certificate /etc/ssl/www.example.com.cer;
      ssl_certificate_key /etc/ssl/www.example.com.key;
    }

Explanation:

Server will listen on port 80 (plain) and 443 (encrypted). Certificates are stored in /etc/ssl and server web root for this domain is /var/www/example. Challenge data is therefore stored in /var/www/example/.well-known/acme-challenge.

All plain requests on port 80 are redirected to encrypted port, except for access to challenge data. This will allow http-01 challenge to complete, if the necessary data will be stored in the designated directory.

The command for authorizing `www.example.com` using `acme-client` on the same machine would like this:

    acme-client -c=add -d=www.example.com -w=/var/www/example -y

If remote use of `acme-client` is desired it would look like this:

First terminal:

    acme-client -c=add -d=www.example.com -w=/var/acme/local

Second terminal (execute when `acme-client` tells that user interaction is required to proceed):

    rsync -au /var/acme/local/.well-known/acme-challenge host:/var/www/example/.well-known/acme-challenge
