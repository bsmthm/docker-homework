# Домашняя работа. Docker и микросервисная архитектура

## Цель работы

Закрепление знаний по технологии контейнеризации Docker: создание Dockerfile, сборка Docker-образа и запуск контейнера.

## 1. Создание Dockerfile

Для выполнения задания использован базовый образ `continuumio/miniconda3:latest`.

Содержимое Dockerfile:

```dockerfile
FROM continuumio/miniconda3:latest

WORKDIR /app

COPY 1.sh /app/1.sh

RUN chmod +x /app/1.sh

RUN pip install mlflow boto3 pymysql

CMD ["./1.sh"]
```

## 2. Создание shell-скрипта

Создан файл `1.sh`, который выводит приветственное сообщение:

```sh
#!/bin/sh
echo "Hello Netology"
```

Файлу выданы права на исполнение.

## 3. Сборка Docker-образа

Для сборки использована команда:

```powershell
docker build --no-cache -t netology-ml:netology-ml .
```

Результат сборки сохранён в файле `build.log`.

## 4. Запуск контейнера

Для запуска контейнера использована команда:

```powershell
docker run --rm netology-ml:netology-ml
```

Результат выполнения:

```text
Hello Netology
```

## 5. Вывод

В ходе выполнения домашней работы был создан Dockerfile на основе образа `continuumio/miniconda3:latest`.

В контейнер скопирован shell-скрипт `1.sh`, настроены права на его исполнение и установлены Python-пакеты:

- mlflow
- boto3
- pymysql

Docker-образ успешно собран с тегом `netology-ml:netology-ml`.

Контейнер успешно запущен, скрипт выполнился и вывел ожидаемое сообщение `Hello Netology`.

## Приложения

- `Dockerfile` — инструкция для сборки Docker-образа.
- `1.sh` — исполняемый shell-скрипт.
- `build.log` — лог сборки Docker-образа.
- `run.log` — лог результат запуска контейнера.