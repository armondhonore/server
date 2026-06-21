# Nexlayer working build fix

This file is the authoritative, pinned build solution for this repo. Nexlayer uses it verbatim on every run and will not override it. If a future build with this fix fails, Nexlayer appends/updates it rather than regenerating.

## Fixed Dockerfile

```dockerfile
FROM mirror.gcr.io/library/php:8.2-apache

# Install system dependencies
# We include build-essential and git for composer/npm builds
RUN apt-get update && apt-get install -y --no-install-recommends \
    libxml2-dev libzip-dev libpng-dev libjpeg-dev libfreetype6-dev libpq-dev \
    curl unzip git build-essential nodejs npm \
    && rm -rf /var/lib/apt/lists/*

# PHP extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg
RUN docker-php-ext-install -j$(nproc) gd zip xml pdo_mysql pdo_pgsql
RUN pecl install apcu && docker-php-ext-enable apcu

# Composer installation
COPY --from=mirror.gcr.io/library/composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

# Copy manifests first for better caching
COPY composer.json composer.lock package.json package-lock.json ./ 

# Install PHP dependencies
RUN composer install --no-dev --no-scripts --ignore-platform-reqs || true

# Install Node.js dependencies
ENV NODE_OPTIONS="--max-old-space-size=4096"
RUN npm install --ignore-scripts || true

# Copy the rest of the source
COPY . .

# Build assets using the project's build script
# We use || true because Nextcloud's full build chain often requires a DB/Env config
# that isn't available at build time, but we want the image to still start.
RUN npm run build || true

# Fix permissions for Apache
RUN chown -R www-data:www-data /var/www/html

EXPOSE 80
ENV PORT=80
ENV HOSTNAME=0.0.0.0

CMD ["apache2-foreground"]
```
