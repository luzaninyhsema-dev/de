## Node.js для JavaScript

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

Выполняем все этапы работы с проектом по примеру с [Nginx](/LabworksDocker/Nginx.md)

### 1. Подготовка

> **Создание проекта лучше начинаем с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Останавливаем все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удаляем все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```

Или так удаляем все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очищаем все ненужные (учебные) тома:
```shell
docker volume prune -a
```
Опционально:

Удаляем все образы:
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

- [Подробней про управление Docker в шпаргалке](/content/Docker/DockerReminder.md)

***

### 2. Получение образа, создание и запуск контейнера с Node.js

Запускаем **Node.js REPL**:
```shell
docker run -it --rm node:alpine node
```
![](/LabworksDocker/img/Startnodejs.PNG)

И запускаем скрипт:
```shell
console.log('Hello from Docker!');
```
![](/LabworksDocker/img/Startscript.PNG)

Для выхода из консоли:
```shell
.exit
```
или сразу всё вместе:
```shell
docker run --rm node:alpine node -e "console.log('Hello')"
```