## Тест скорости интернета (в РФ может не работать из-за блокировок РКН!)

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
> **Prune** — удаляйте ненужные контейнеры, чтобы не засорять ваш Docker!

Или так удаляем все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очищаем все ненужные (учебные) тома:
```shell
docker volume prune -a
```
Опционально: можно удалить образы и кеш сборок в Docker

Удаляем все образы:
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

***

### 2. Получение образа, создание и запуск контейнера Speedtest

```shell
docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest
```
![](/LabworksDocker/img/StartSpeedTest.PNG)

[Открываем в браузере http://localhost:158/](http://localhost:158/)

![](/LabworksDocker/img/SiteSpeedTest.PNG)