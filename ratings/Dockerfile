# Build the ratings application on top of a PHP Apache image.
FROM php:7.4-apache

# Install required PHP extensions and system packages.
RUN apt-get update && apt-get install -yqq unzip libzip-dev \
    && docker-php-ext-install pdo_mysql opcache zip

# Enable Instana auto-profiling for PHP.
RUN echo "instana.enable_auto_profile=1" > "/usr/local/etc/php/conf.d/zzz-instana-extras.ini"

# Copy Apache status configuration for local diagnostics.
COPY status.conf /etc/apache2/mods-available/status.conf

# Enable Apache rewrite and status modules.
RUN a2enmod rewrite && a2enmod status

# Set the web root for the Symfony app.
WORKDIR /var/www/html

# Copy the application source into the web root.
COPY html/ /var/www/html

# Copy Composer into the image and install PHP dependencies.
COPY --from=composer /usr/bin/composer /usr/bin/composer
RUN composer install

# Make sure the Symfony app has writable runtime directories.
RUN rm -Rf /var/www/var/*
RUN chown -R www-data /var/www
RUN chmod -R 777 /var/www

