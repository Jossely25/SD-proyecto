FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

LABEL maintainer="jhon Mendez" \
      version="1.0" \
      description="Dockerfile for vtiger"

RUN sed -i 's|http://archive.ubuntu.com/ubuntu|http://us.archive.ubuntu.com/ubuntu|g' /etc/apt/sources.list

RUN apt-get update && apt-get install -y \
      apache2 \
      php \
      libapache2-mod-php \
      php-cli \
      php-common \
      php-curl \
      php-zip \
      php-gd \
      php-mysql \
      php-xml \
      php-mbstring \
      php-json \
      php-intl \
      php-imap \
      php-soap \
      php-ldap \
      unzip \
      wget \
      cron \
      && apt-get clean \
      && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html
RUN wget https://sourceforge.net/projects/vtigercrm/files/vtiger%20CRM%208.3.0/Core%20Product/vtigercrm8.3.0.tar.gz/download -O vtigercrm8.3.0.tar.gz && \
    tar -xzf vtigercrm8.3.0.tar.gz && \
    mv vtigercrm/* . && \
    rm -rf vtigercrm vtigercrm8.3.0.tar.gz

RUN chown -R www-data:www-data /var/www/html
RUN chmod -R 755 /var/www/html

EXPOSE 80

CMD ["apachectl", "-D", "FOREGROUND"]
