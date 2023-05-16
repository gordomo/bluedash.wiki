# Docker config files

### docker-compose.yml:
version: '3'
services:
  www:
    build: .
    ports:
      - "80:80"
    volumes:
      - ./www/:/var/www/html/
    links:
      - mysql
    networks:
      - default
    environment:
      APP_ENV: dev
      DATABASE_URL: mysql://bluedash_user:password1234@mysql:3306/bluedash?serverVersion=5.7

  mysql:
    image: mysql:5.7.16
    command: --default-authentication-plugin=mysql_native_password
    ports:
      - 3306:3306
    volumes:
      - persistent:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: password1234
      MYSQL_DATABASE: bluedash
      MYSQL_USER: bluedash_user
      MYSQL_PASSWORD: password1234
    networks:
      - default
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    links:
      - mysql:mysql
    ports:
      - 8000:80
    environment:
      MYSQL_ROOT_PASSWORD: password1234
      PMA_HOST: mysql
      PMA_USER: bluedash_user
      PMA_PASSWORD: password1234
      UPLOAD_LIMIT: 640M
volumes:
   persistent:







### Dockerfile:
FROM php:7.3-apache
RUN docker-php-ext-install mysqli \
pdo pdo_mysql

RUN  apt-get update \
&& apt-get install -y libzip-dev \
&& apt-get install -y zlib1g-dev \
&& apt-get install -y sendmail \
&& apt-get install -y libpng-dev \
&& rm -rf /var/lib/apt/lists/* \
&& docker-php-ext-install zip \
&& docker-php-ext-install gd

RUN curl -sS https://getcomposer.org/installer | php && mv composer.phar /usr/local/bin/composer

WORKDIR /var/www/html

RUN echo "sendmail_path=/usr/sbin/sendmail -t -i" >> /usr/local/etc/php/conf.d/sendmail.ini
RUN sed -i '/#!\/bin\/sh/aservice sendmail restart' /usr/local/bin/docker-php-entrypoint
RUN sed -i '/#!\/bin\/sh/aecho "$(hostname -i)\t$(hostname) $(hostname).localhost" >> /etc/hosts' /usr/local/bin/docker-php-entrypoint

COPY www/symfony.conf /etc/apache2/sites-available/symfony.conf
RUN a2dissite 000-default.conf
RUN a2ensite symfony.conf
RUN rm -rf /var/lib/apt/lists/*
RUN export PATH="$HOME/.symfony/bin:$PATH"


