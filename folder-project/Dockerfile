FROM php:8.4-fpm

RUN apt-get update && apt-get install -y \
    git unzip curl libpng-dev libonig-dev libxml2-dev libzip-dev \
    libfreetype6-dev libjpeg62-turbo-dev libicu-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install pdo pdo_mysql gd mbstring xml zip bcmath intl

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www
# Ubah WORKDIR jika ingin custom folder project (tempat simpan folder project)
# jika ingin simpan di /lintasawan maka ubah dari WORKDIR /var/www menjadi WORKDIR /lintasawan
COPY . .

RUN composer install --optimize-autoloader --no-dev

# Jika menggunakan custom folder jangan lupa /var/www ganti ke /lintasawan
RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache
RUN chmod -R 775 /var/www/storage /var/www/bootstrap/cache

# Jika menggunakan custom folder jangan lupa /var/www ganti ke /lintasawan
RUN echo '#!/bin/sh\n\
chown -R www-data:www-data /var/www/storage/app/public 2>/dev/null || true\n\
php artisan storage:link --force 2>/dev/null || true\n\
exec php-fpm' > /usr/local/bin/entrypoint.sh && chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 9000
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]