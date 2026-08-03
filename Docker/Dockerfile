FROM php:8.3-apache

# Set Apache document root
ENV APACHE_DOCUMENT_ROOT /var/www/html/pub
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf
RUN sed -ri -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf

# Enable Apache mod_rewrite
RUN a2enmod rewrite

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    libzip-dev \
    libonig-dev \
    libxml2-dev \
    curl \
    libcurl4-openssl-dev \
    libicu-dev \
    libsodium-dev \
    libxslt1-dev \
    unzip \
    git \
    cron \
    && rm -rf /var/lib/apt/lists/*

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Install PHP extensions
RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install \
    bcmath \
    ctype \
    curl \
    fileinfo \
    ftp \
    gd \
    intl \
    mbstring \
    pdo \
    pdo_mysql \
    xml \
    zip \
    opcache \
    soap \
    sockets \
    xsl \
    sodium

# Install Redis via PECL
RUN pecl install redis \
    && docker-php-ext-enable redis

# Install Xdebug via PECL
RUN pecl install xdebug

# Configure PHP settings for Magento
RUN echo "memory_limit = 4G" > /usr/local/etc/php/conf.d/magento.ini \
    && echo "max_execution_time = 1800" >> /usr/local/etc/php/conf.d/magento.ini \
    && echo "zlib.output_compression = On" >> /usr/local/etc/php/conf.d/magento.ini \
    && echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/magento.ini \
    && echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/magento.ini

# Copy custom configurations
COPY php.ini /usr/local/etc/php/conf.d/custom.ini
COPY xdebug.ini /usr/local/etc/php/conf.d/xdebug.ini
COPY vhost.conf /etc/apache2/sites-available/000-default.conf

WORKDIR /var/www/html

RUN chown -R www-data:www-data /var/www/html
