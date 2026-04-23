# syntax=docker/dockerfile:1.4

# ================================
# Stage 1: Composer Dependencies
# ================================
FROM composer:2.7 AS vendor

WORKDIR /app

# Copy composer files
COPY composer.json composer.lock ./

# Install dependencies with cache mount
RUN --mount=type=cache,target=/tmp/cache \
    composer install \
    --no-dev \
    --no-scripts \
    --no-autoloader \
    --prefer-dist \
    --ignore-platform-reqs

# Copy app source
COPY . .

# Dump autoloader
RUN composer dump-autoload --optimize --classmap-authoritative


# ================================
# Stage 2: Frontend Assets
# ================================
FROM node:20-alpine AS frontend

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install with cache
RUN --mount=type=cache,target=/root/.npm \
    npm ci --only=production

# Copy source
COPY . .

# Build assets
RUN npm run build


# ================================
# Stage 3: Production Runtime
# ================================
FROM php:8.2-fpm-alpine AS production

LABEL maintainer="Your Name <your.email@example.com>"
LABEL version="1.0"
LABEL description="Laravel Application"

# Install system dependencies
RUN apk add --no-cache \
    libpng \
    libjpeg-turbo \
    libwebp \
    freetype \
    libzip \
    postgresql-libs \
    mysql-client \
    dcron \
    supervisor \
    && rm -rf /var/cache/apk/*

# Install PHP extensions
RUN apk add --no-cache --virtual .build-deps \
    $PHPIZE_DEPS \
    libpng-dev \
    libjpeg-turbo-dev \
    libwebp-dev \
    freetype-dev \
    libzip-dev \
    postgresql-dev \
    oniguruma-dev \
    && docker-php-ext-configure gd \
        --with-freetype \
        --with-jpeg \
        --with-webp \
    && docker-php-ext-install -j$(nproc) \
        pdo_mysql \
        pdo_pgsql \
        gd \
        zip \
        opcache \
        pcntl \
        bcmath \
        mbstring \
        exif \
    && pecl install redis-6.0.2 \
    && docker-php-ext-enable redis \
    && apk del .build-deps \
    && rm -rf /tmp/pear

# Copy PHP configurations
COPY docker/php/php.ini /usr/local/etc/php/conf.d/99-custom.ini
COPY docker/php/opcache.ini /usr/local/etc/php/conf.d/opcache.ini

# Create system user
RUN addgroup -g 1000 www && \
    adduser -D -u 1000 -G www www

WORKDIR /var/www

# Copy vendor from composer stage
COPY --from=vendor --chown=www:www /app/vendor ./vendor

# Copy frontend assets from frontend stage
COPY --from=frontend --chown=www:www /app/public/build ./public/build

# Copy application files
COPY --chown=www:www . .

# Create necessary directories
RUN mkdir -p \
    storage/framework/cache \
    storage/framework/sessions \
    storage/framework/views \
    storage/logs \
    bootstrap/cache

# Set permissions
RUN chown -R www:www \
    storage \
    bootstrap/cache \
    && chmod -R 775 \
    storage \
    bootstrap/cache

# Cache Laravel configs (comment out for development)
RUN php artisan config:cache && \
    php artisan route:cache && \
    php artisan view:cache

USER www

EXPOSE 9000

CMD ["php-fpm"]


# ================================
# Stage 4: Development
# ================================
FROM production AS development

USER root

# Install development tools
RUN apk add --no-cache \
    git \
    bash \
    vim \
    curl \
    nodejs \
    npm

# Install Xdebug
RUN apk add --no-cache --virtual .xdebug-deps $PHPIZE_DEPS \
    && pecl install xdebug-3.3.1 \
    && docker-php-ext-enable xdebug \
    && apk del .xdebug-deps

# Xdebug configuration
RUN echo "xdebug.mode=debug,coverage" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.client_port=9003" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.start_with_request=yes" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini

# Clear caches for development
RUN rm -rf /var/www/bootstrap/cache/*.php

USER www


# ================================
# Stage 5: Queue Worker
# ================================
FROM production AS queue

CMD ["php", "artisan", "queue:work", "--tries=3", "--timeout=90", "--sleep=3", "--max-jobs=1000", "--max-time=3600"]


# ================================
# Stage 6: Scheduler
# ================================
FROM production AS scheduler

USER root

# Setup cron
RUN echo "* * * * * cd /var/www && php artisan schedule:run >> /var/log/cron.log 2>&1" > /etc/crontabs/www \
    && touch /var/log/cron.log \
    && chown www:www /var/log/cron.log

USER www

CMD ["crond", "-f", "-l", "2"]
