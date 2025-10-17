# Лабораторная работа №2: Bad и Good Practices в Docker

## Описание
В данной лабораторной работе созданы два Dockerfile: "плохой" (`Dockerfile.bad`) и "хороший" (`Dockerfile.good`) для простого Python-приложения (`app.py`), которое выводит "Hello World from Docker!". В "плохом" Dockerfile намеренно допущены три bad practices. В "хорошем" они исправлены. Также описаны две bad practices при работе с контейнерами.

## Плохой Dockerfile (Dockerfile.bad)
```dockerfile
FROM python

WORKDIR /app

COPY . /app

RUN pip install flask

CMD ["python", "app.py"]
```

### Bad Practices в плохом Dockerfile
1. **Не указана версия базового образа (FROM python)**  
   **Почему плохая?** Без указания тега Docker использует `latest`, который может измениться со временем. Это нарушает воспроизводимость: сборка сегодня может работать, а завтра — сломаться из-за обновлений в образе.  
   **Как исправлено?** В `Dockerfile.good` используется `FROM python:3.10-slim` — конкретная версия и минимальный образ.  
   **Влияние исправления:** Образ стал меньше (~100MB вместо ~1GB), сборка стабильна, предсказуема для CI/CD и production.  
   **Скриншот:** `docker_images.png` (показывает меньший размер `good-app`).

2. **Установка пакетов без очистки кэша (RUN pip install)**  
   **Почему плохая?** Pip сохраняет кэш и временные файлы в слое, увеличивая размер образа. Это замедляет скачивание и развертывание,浪费 дискового пространства.  
   **Как исправлено?** В `Dockerfile.good` добавлен флаг `--no-cache-dir` в `pip install`, а команды объединены в один `RUN` для минимизации слоёв.  
   **Влияние исправления:** Размер образа уменьшился на 10-50MB, быстрее скачивается, подходит для production.  
   **Скриншот:** `docker_images.png` (сравнение размеров `bad-app` и `good-app`).

3. **Запуск как root-пользователь (нет USER)**  
   **Почему плохая?** Запуск контейнера от root опасен: при взломе атакующий получает полный контроль. Это нарушает принцип минимальных привилегий.  
   **Как исправлено?** В `Dockerfile.good` добавлены `useradd -m appuser` и `USER appuser` для запуска от non-root пользователя.  
   **Влияние исправления:** Повышена безопасность, приложение ограничено в правах, соответствует стандартам безопасности (например, Docker Security Scanning).  
   **Скриншот:** `whoami.png` (показывает `root` для `bad-app` и `appuser` для `good-app`).

## Хороший Dockerfile (Dockerfile.good)
```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY app.py /app/app.py

RUN pip install --no-cache-dir flask && \
    useradd -m appuser

USER appuser

CMD ["python", "app.py"]
```

## Bad Practices при работе с контейнерами
1. **Запуск контейнеров без ограничения ресурсов**  
   **Описание:** Запуск контейнера без флагов `--memory` или `--cpus` позволяет ему использовать все ресурсы хоста (CPU, RAM), что может привести к сбоям других контейнеров или системы.  
   **Исправление:** Используй `docker run --memory=512m --cpus=1 my-image` для ограничения ресурсов.  
   **Влияние:** Повышает стабильность системы, предотвращает DoS-атаки в multi-tenant средах (например, Kubernetes).  

2. **Хранение данных внутри контейнера без volumes**  
   **Описание:** Если данные (например, БД или логи) хранятся внутри контейнера, они теряются при его удалении или перезапуске, что недопустимо для production.  
   **Исправление:** Используй `docker run -v /host/data:/app/data my-image` для монтирования данных на хост.  
   **Влияние:** Данные сохраняются, упрощается бэкап и миграция, обеспечивается их долговечность.

## Скриншоты для отчёта
1. **docker_version.png**: Вывод команды `docker --version` (показывает версию Docker).
2. **hello_world.png**: Вывод команды `docker run hello-world` (подтверждает работу Docker).
3. **app_py.png**: Содержимое файла `app.py` (`cat app.py` или открытый в редакторе).
4. **dockerfile_bad.png**: Содержимое файла `Dockerfile.bad` (`cat Dockerfile.bad` или в редакторе).
5. **dockerfile_good.png**: Содержимое файла `Dockerfile.good` (`cat Dockerfile.good` или в редакторе).
6. **docker_images.png**: Вывод команды `docker images` (сравнение размеров `bad-app` и `good-app`).
7. **bad_run.png**: Вывод команды `docker run bad-app` (показывает "Hello World from Docker!").
8. **good_run.png**: Вывод команды `docker run good-app` (показывает "Hello World from Docker!").
9. **whoami.png**: Вывод команд `docker run bad-app whoami` и `docker run good-app whoami` (показывает `root` и `appuser` соответственно).

## Выполнение
1. Создано приложение `app.py`.
2. Созданы `Dockerfile.bad` и `Dockerfile.good`.
3. Собраны образы: `docker build -f Dockerfile.bad -t bad-app .` и `docker build -f Dockerfile.good -t good-app .`.
4. Протестированы контейнеры: оба выводят "Hello World from Docker!".
5. Проверены пользователи: `bad-app` работает от `root`, `good-app` — от `appuser` (см. `whoami.png`).
6. Сравнены размеры образов: `good-app` меньше за счёт `slim` и `--no-cache-dir` (см. `docker_images.png`).