## Adminer (альтернатива phpMyAdmin)

Запуск **Adminer** для управления БД

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

Выполняем все этапы работы с проектом по примеру с [Nginx](/LabworksDocker/Nginx.md)

***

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

Удаляем всех образов
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```


***

### 2. Установка и запуск

Запускаем **Adminer** в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```
- ![](/LabworksDocker/img/admin.PNG)

- [Открываем в браузере: http://localhost:8084](http://localhost:8084)

- ![](/LabworksDocker/img/Browseradmin.PNG)
Необязательно: при необходимости из этого же образа создаём ещё один контейнер:
```shell
docker run -d \
  --name adminer_2 \
  -p 8085:8080 \
  adminer:latest
```
[Открываем в браузере: http://localhost:8085](http://localhost:8085)


- > Без отдельно запущенного контейнера с БД PostgreSQL и связи с ним админ-панель работаеть не будет!
- > Заполнять данные админ-панели не нужно!