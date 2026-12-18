# Baikal on nginx + php-fpm, built from this checkout.
# Layout and entrypoint follow https://github.com/ckulka/baikal-docker (MIT),
# whose images stopped at Baikal 0.10.1 and PHP 8.2.
#
#   docker build -f docker/Dockerfile -t harbor.comms.irontec.com/aps/baikal:<version> .

FROM composer:2 AS builder

WORKDIR /build/baikal
COPY Core Core
COPY html html
COPY LICENSE README.md composer.json ./
RUN mkdir -p Specific/db config \
 && touch Specific/db/.empty config/.empty \
 && composer config platform.php 8.4 \
 && composer install --no-interaction --no-dev --optimize-autoloader \
 && rm composer.json composer.lock
COPY Specific/.htaccess Specific/.htaccess

FROM nginx:stable-trixie

# Debian trixie ships PHP 8.4 itself: no third-party repository.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
    php8.4-cli \
    php8.4-curl \
    php8.4-fpm \
    php8.4-mbstring \
    php8.4-mysql \
    php8.4-sqlite3 \
    php8.4-xml \
 && rm -rf /var/lib/apt/lists/* \
 && sed -i 's/www-data/nginx/' /etc/php/8.4/fpm/pool.d/www.conf \
 && sed -i 's|^listen = .*|listen = /var/run/php-fpm.sock|' /etc/php/8.4/fpm/pool.d/www.conf \
 && mkdir -p /run/php

COPY docker/docker-entrypoint.d/ /docker-entrypoint.d/
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder --chown=nginx:nginx /build/baikal /var/www/baikal

VOLUME /var/www/baikal/config
VOLUME /var/www/baikal/Specific
