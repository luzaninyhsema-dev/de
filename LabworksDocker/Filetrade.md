## Файловый обменник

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

Удаляем все образы:
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```


***

### 2. Загружаем, создаём и запускаем контейнер с **simple-http-server** для раздачи файлов

в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name my-apache-server \
  -p 8084:80 \
  -v "$(pwd):/usr/local/apache2/htdocs/" \
  httpd:alpine
```
![](/LabworksDocker/img/Startfiletrade.PNG)

[Открываем в браузере: http://localhost:8084](http://localhost:8084)

![](/LabworksDocker/img/httpfiletrade.PNG)