FROM php:8.3-fpm-alpine

RUN apk add --no-cache \
    bash git curl unzip libpng-dev libzip-dev oniguruma-dev icu-dev \
    mariadb-connector-c-dev zlib-dev

RUN docker-php-ext-install pdo pdo_mysql mbstring zip gd intl

# Composer CLI ติดมากับ image
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
