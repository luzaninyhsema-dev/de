## Welcome to Docker

### 1. Подготовка


Останавливем все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удаляем все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```

Или удаляем все учебные контейнеры (включая запущенные — принудительно):
```shell
docker rm -f $(docker ps -aq)
```
Очищаем все ненужное:
```shell
docker volume prune -a
```
можно удалить образы и кеш сборок в Docker:

Удаляем все образы
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

***

### 2. Перед созданием проекта убеждаемся, что порт `8088` не занят другим приложением!

Проверяем порт `8088` для **Linux/Mac/WSL**:
```shell
netstat -tuln | grep :8088
```
Проверяем порт `8088` для **Windows**:
```shell
netstat -aon | findstr :8088
```

### 3. Загружаем образ, создаем и запускаем контейнер
```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```
[открыть http://localhost:8088 в браузере](http://localhost:8088)
![](/Welcome-to-Docker/img/OpenContainer.PNG)

Заходим в контейнер
```shell
docker exec -it welcome-to-docker /bin/sh
```

Повыполняем разные команды:

Показ ин-фы по ОС
```shell
uname -a
```
```shell
cat /etc/os-release
```
Диспетчер ресурсов
```shell
top
```
![](/Welcome-to-Docker/img/top.PNG)
```shell
tree
```
![](/Welcome-to-Docker/img/tree.PNG)

Обновляем источники приложений
```shell
apk update && apk upgrade
```
Устанавливаем приложение
```shell
apk add fastfetch
```
Запускаем приложение
```shell
fastfetch
```
![](/Welcome-to-Docker/img/fastfetchwtd.PNG)
Выходим из контейнера
```shell
exit
```