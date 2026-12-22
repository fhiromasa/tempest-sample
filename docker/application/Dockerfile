FROM php:8.5-fpm AS base

WORKDIR /var/www/app

# Composer
COPY --from=composer:2.10 /usr/bin/composer /usr/bin/composer
# Bun
COPY --from=oven/bun:1.4-debian /usr/local/bin/bun /usr/local/bin/bun

RUN apt-get update && apt-get install -y \
    libzip-dev libpng-dev libjpeg-dev libfreetype6-dev libicu-dev libxml2-dev unzip

# install php extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg && \
    docker-php-ext-install -j$(nproc) pdo_mysql ftp zip intl gd bcmath pcntl soap

FROM base AS app-server
COPY composer.json /var/www/app
COPY composer.lock /var/www/app

# この時点ではアプリコードが無いため、scripts(package:discover)と autoload 生成は行わない
# （コンテナ起動時の composer install で生成される）
RUN composer install --no-scripts --no-autoloader --no-interaction

FROM app-server AS vite-dev-server

COPY ./package.json /var/www/app
COPY ./bun.lock /var/www/app

RUN bun install
