## HTTP-сервер для раздачи файлов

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

- [Подробней про управление Docker в шпаргалке](/content/Docker/DockerReminder.md)

***

### 2. Создание каталога и файла проекта

1. Создаём каталог `HTTPserver`
```shell
mkdir HTTPserver && cd HTTPserver
```
2. Создаём тестовый файл в каталоге `HTTPserver`
```shell
echo "Hello from HTTP server" > test.txt
```
3. Запускаем простой HTTP сервер

в **Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```
4. Проверяем
```shell
curl http://localhost:8082/test.txt
```
[Не обязательно: открываем в браузере адрес: localhost:8082](localhost:8082)