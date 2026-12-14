## `MySQL` база данных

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
Опционально: можно удалить образы и кеш сборок в Docker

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

### 2. Получение образа, создание и запуск контейнера

1. Запускаем **MySQL**

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```
![](/LabworksDocker/img/StartSQL.PNG)
2. Подключаемся
```shell
docker exec -it my-mysql mysql -u root -p
```
> Пароль: rootpassword

![](/LabworksDocker/img/passwordSQL.PNG)
### 3. Выполняем несколько команд в базе данных **SQL** для проверки

Получаем список баз данных:
```sql
SHOW DATABASES;
```
![](/LabworksDocker/img/DateBaseSQL.PNG)

Получаем версию:
```sql
SELECT version();
```
![](/LabworksDocker/img/VersionSQL.PNG)

выходим из БД
```sql
exit
```