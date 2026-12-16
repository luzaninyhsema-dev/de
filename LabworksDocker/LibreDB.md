## LibreDB Studio

**LibreDB Studio** — это открытая (MIT-лицензия) веб-IDE для работы с базами данных, которая разворачивается как контейнер Docker рядом с самой базой, а не на машине разработчика. По сути, это «браузерный DataGrip/DBeaver» — единая точка входа для запросов, визуализации и администрирования.

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!


### 1. Подготовка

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

***

### 2. Создание и запуск LibreDB Studio

```shell
docker run -p 3000:3000 ghcr.io/libredb/libredb-studio:latest
```
![](/LabworksDocker/img/StartLibreDB.PNG)

в консоли вы увидите сгенерированные автоматически e-mail и пароль, которые введёте в Sign In интерфейса приложения в [браузере http://localhost:3000](http://localhost:3000)


[Открываем в браузере http://localhost:3000](http://localhost:3000)

Чтобы выйти из проекта в консоли, выполняем `Ctrl+C`

![](/LabworksDocker/img/SiteLibreDB.PNG)

### 3. Удаляем проект

Получаем имя
```shell
docker ps -a
```
останавливаем его, если запущен
```shell
docker stop имя_контейнера
```
удаляем контейнер
```shell
docker rm имя_контейнера
```
получаем имя образа
```shell
docker images
```
и удаляем
```shell
docker image rm ghcr.io/libredb/libredb-studio:latest
```

### Полезные ссылки

- [LibreDB Studio - анонс новой версии](https://www.opennet.ru/opennews/art.shtml?num=66216)
