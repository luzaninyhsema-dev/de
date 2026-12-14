## База данных Redis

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

Удаляем все образы
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

***

### 2. Получаем образа, создаё и запускаем контейнер **Redis**

```shell
docker run -d --name my-redis -p 6379:6379 redis:alpine
```
![](/LabworksDocker/img/redis.PNG)
Подключаемся к **Redis CLI**:
```shell
docker exec -it my-redis redis-cli
```
![](/LabworksDocker/img/joinredis.PNG)