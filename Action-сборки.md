# Предварительная настройка

## 1. Создание репозитория speedtest-service на hub.docker.com

При создании репозитория в поле Name нужно ввести speedtest-service. Остальные поля можно оставить пустыми

## 2. Настройка секретов в github

Нужно создать два секрета:
* DOCKER_USERNAME - логин на dockerhub
* DOCKER_PASSWORD - пароль на dockerhub

# Работа скрипта сборки

Скрипт работает в три последовательных этапа (job)

## 1. Компиляция исходников iperf

Использует:
* scripts/build_iperf.sh
* submodule iPerf (поэтому необходим recursive при загрузке репозитория (checkout), иначе папка будет пустая)

Результат:
* бинарный файл iperf 

## 2. Сборка необходимых файлов для контейнера

Использует:
* VERSION
* server.py 
* iperf_wrapper.py
* Dockerfile
* requirements.txt
* iperf (скачивается из артефактов сборки с предыдущего шага)

Результат - папка со всеми этими файлами (кроме VERSION)

## 3. Сборка и публикация контейнера

Использует:
* Артефакт сборки со второго шага
* Файл VERSION из репозитория

Результат:
* Публикация контейнера на dockerhub (доступен как $login/speedtest-service:$version, например, skoltech@speedtest-service: 0.0.1)
