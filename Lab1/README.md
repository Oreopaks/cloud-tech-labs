# Лабораторная работа №1: Настройка NGINX с HTTPS, виртуальными хостами и alias

**Дата выполнения**: 17 октября 2025  
**Автор**: Олег  
**Цель**: Настроить веб-сервер NGINX на сервере Ubuntu для обслуживания двух pet-проектов с поддержкой HTTPS, виртуальными хостами и дополнительными возможностями.

## Задание
Настроить NGINX по следующим требованиям:
- ✅ Работа по HTTPS с сертификатом
- ✅ Принудительное перенаправление HTTP-запросов (порт 80) на HTTPS (порт 443)
- ✅ Использование `alias` для создания псевдонимов путей
- ✅ Виртуальные хосты для обслуживания нескольких доменных имен на одном сервере
- ✅ Два pet-проекта, доступных по HTTPS на поддоменах


## Ход выполнения

### 1. Установка NGINX
Установлен NGINX версии 1.24.0 на чистый сервер Ubuntu:
```bash
sudo apt update
sudo apt install nginx -y
```
Проверены версия и статус службы:
```bash
nginx -v
sudo systemctl status nginx
```
NGINX успешно запущен (`active (running)`).  
**Скриншот**: `nginx_version_status.png`  
![Версия и статус NGINX](screenshots/nginx_version_status.png)

### 2. Создание pet-проектов
Созданы директории и HTML-файлы для двух pet-проектов:  
- Для `project1.securevpnshop.online`:
  ```bash
  sudo mkdir -p /var/www/project1/html
  echo '<html><body><h1>Project 1: Secure VPN Shop</h1></body></html>' | sudo tee /var/www/project1/html/index.html
  ```
- Для `project2.securevpnshop.online`:
  ```bash
  sudo mkdir -p /var/www/project2/html
  echo '<html><body><h1>Project 2: Secure VPN Shop</h1></body></html>' | sudo tee /var/www/project2/html/index.html
  ```
Установлены права доступа:
```bash
sudo chown -R www-data:www-data /var/www/
sudo chmod -R 755 /var/www/
```
Проверено содержимое:
```bash
cat /var/www/project1/html/index.html
cat /var/www/project2/html/index.html
ls -R /var/www/
```
**Скриншот**: `project_files.png`  
![Структура проектов](screenshots/project_files.png)

### 3. Настройка NGINX
Созданы конфигурационные файлы для виртуальных хостов:  
- `/etc/nginx/sites-available/project1.securevpnshop.online`  
- `/etc/nginx/sites-available/project2.securevpnshop.online`  

Содержимое для `project1.securevpnshop.online`:
```nginx
server {
    listen 80;
    server_name project1.securevpnshop.online;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name project1.securevpnshop.online;

    ssl_certificate /etc/letsencrypt/live/securevpnshop.online/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/securevpnshop.online/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    root /var/www/project1/html;
    index index.html;

    location /static/ {
        alias /var/www/project1/html/;
    }

    location / {
        try_files $uri $uri/ /index.html;
        gzip on;
        gzip_types text/html;
    }

    access_log /var/log/nginx/project1_access.log;
    error_log /var/log/nginx/project1_error.log;
}
```
Содержимое для `project2.securevpnshop.online`:
```nginx
server {
    listen 80;
    server_name project2.securevpnshop.online;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl;
    server_name project2.securevpnshop.online;

    ssl_certificate /etc/letsencrypt/live/securevpnshop.online/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/securevpnshop.online/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    root /var/www/project2/html;
    index index.html;

    location /static/ {
        alias /var/www/project2/html/;
    }

    location / {
        try_files $uri $uri/ /index.html;
        gzip on;
        gzip_types text/html;
    }

    access_log /var/log/nginx/project2_access.log;
    error_log /var/log/nginx/project2_error.log;
}
```
Активированы конфиги:
```bash
sudo ln -s /etc/nginx/sites-available/project1.securevpnshop.online /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/project2.securevpnshop.online /etc/nginx/sites-enabled/
```
Проверена конфигурация и перезапущен NGINX:
```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl status nginx
```
**Скриншот**: `nginx_configs.png`  
![Конфиги NGINX](screenshots/nginx_configs.png)  
**Скриншот**: `sites_enabled.png`  
![Активированные сайты](screenshots/sites_enabled.png)  
**Скриншот**: `nginx_test.png`  
![Проверка конфигурации](screenshots/nginx_test.png)

### 4. Установка Certbot и получение SSL
Установлен Certbot:
```bash
sudo apt install certbot python3-certbot-nginx -y
```
Получен сертификат, покрывающий `securevpnshop.online`, `project1.securevpnshop.online` и `project2.securevpnshop.online`:
```bash
sudo certbot --nginx -d securevpnshop.online -d project1.securevpnshop.online -d project2.securevpnshop.online
```
Проверено наличие сертификата:
```bash
sudo certbot certificates
```
Сертификат доступен в `/etc/letsencrypt/live/securevpnshop.online/`, валиден до 2 января 2026.  
**Скриншот**: `certbot_certificates.png`  
![Сертификаты](screenshots/certbot_certificates.png)

### 5. Настройка DNS
Настроены A-записи для `securevpnshop.online`, `project1.securevpnshop.online`, `project2.securevpnshop.online` и wildcard `*.securevpnshop.online`, указывающие на IP `138.124.99.157`.  
**Скриншот**: `dns_settings.png`  
![DNS настройки](screenshots/dns_settings.png)

### 6. Тестирование
- **HTTPS**:  
  - `https://project1.securevpnshop.online` отображает "Project 1: Secure VPN Shop".  
  - `https://project2.securevpnshop.online` отображает "Project 2: Secure VPN Shop".  
  - Проверен зелёный замочек SSL.  
  **Скриншот**: `browser_projects.png`  
  ![Контент страниц](screenshots/browser_projects.png)  

- **Перенаправление HTTP->HTTPS**:  
  ```bash
  curl -I http://project1.securevpnshop.online
  curl -I http://project2.securevpnshop.online
  ```
  Возвращает `HTTP/1.1 301 Moved Permanently` с `Location: https://...`.  
  **Скриншот**: `redirect_curl.png`  
  ![Редирект](screenshots/redirect_curl.png)  

- **Alias**:  
  - `https://project1.securevpnshop.online/static/index.html` и `https://project2.securevpnshop.online/static/index.html` отображают тот же контент, что и главные страницы.  
  **Скриншот**: `alias_projects.png`  
  ![Alias](screenshots/alias_projects.png)

- **Gzip**:  
  ```bash
  curl -I -H "Accept-Encoding: gzip" https://project1.securevpnshop.online
  curl -I -H "Accept-Encoding: gzip" https://project2.securevpnshop.online
  ```
  Возвращает `Content-Encoding: gzip`.  
  **Скриншот**: `gzip_curl.png`  
  ![Gzip](screenshots/gzip_curl.png)

Проверены логи при необходимости:
```bash
sudo tail -f /var/log/nginx/project1_error.log
sudo tail -f /var/log/nginx/project2_error.log
```

## Результат
Успешно настроен веб-сервер NGINX, который:
- ✅ Обслуживает два pet-проекта по HTTPS на поддоменах `project1.securevpnshop.online` и `project2.securevpnshop.online`
- ✅ Использует SSL-сертификаты от Let's Encrypt (валидны до 2 января 2026)
- ✅ Автоматически перенаправляет HTTP-трафик на HTTPS (код 301)
- ✅ Применяет виртуальные хосты для разделения проектов
- ✅ Использует директиву `alias` для путей `/static/`
- ✅ Применяет сжатие gzip для оптимизации передачи данных

DNS настроен корректно, все требования технического задания выполнены.

## Вывод
В ходе выполнения лабораторной работы были получены практические навыки:
1. Установки и базовой настройки веб-сервера NGINX
2. Работы с SSL/TLS сертификатами через Certbot (Let's Encrypt)
3. Настройки виртуальных хостов для нескольких доменов
4. Использования директивы `alias` для переопределения путей
5. Настройки принудительного перенаправления HTTP→HTTPS
6. Применения сжатия gzip для оптимизации производительности
7. Работы с DNS-записями и конфигурацией доменных имён

Настроенный веб-сервер готов к использованию в продакшене и соответствует современным стандартам безопасности.