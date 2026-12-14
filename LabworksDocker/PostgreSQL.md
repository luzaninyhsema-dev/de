## PostgreSQL

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

Выполняем все этапы работы с проектом по примеру с [Nginx](/LabworksDocker/Nginx.md)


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

### 2. Получаем образа с PostgreSQL, создаём и запускаем контейнер

**Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```
Пароль очевиден: `mysecretpassword`
![](/LabworksDocker/img/zapysk.PNG)
Подключаемся:
```shell
docker exec -it my-postgres psql -U postgres
```
- Выполняем несколько демонстрационных команд, например:

Получаем список баз данных:
```sql
\l
```
![](/LabworksDocker/img/basedannie.PNG)
Получаем версию:
```sql
SELECT version();
```
![](/LabworksDocker/img/version.PNG)
выйти из БД
```sql
exit
```