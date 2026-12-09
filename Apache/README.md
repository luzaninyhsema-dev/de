## Apache со статический сайтом внутри контейнера

- > ## Для выполнения этого задания используйте WSL или любой другой Linux!

Выполняем все этапы работы с проектом по примеру с [Nginx](/Docker/README.md)

### 1. Подготовка

Оставливаем все запущенные контейнеры:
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

### 2. Получаем образ, создаём и запускаем контейнер:

```shell
docker run -d --name my-apache -p 8081:80 httpd
```
- [Открываем в браузере: http://localhost:8081](http://localhost:8081)

- ![](/Apache/img/itworks.PNG)

### 3. Редактируем веб-страницы в контейнере

Заходим в контейнер
```shell
docker exec -it my-apache bash
```
Устанавливаем в контейнере текстовый редактор командной строки **Micro**:
```shell
apt update && apt install -y micro
```
![](/Apache/img/micro.PNG)
Открываем файл `index.html` для редактирования содержимого
```shell
micro /usr/local/apache2/htdocs/index.html
```
- ![](/Apache/img/dock.PNG)
> Чтобы в веб-странице поддерживался русский язык, вставляем тэг `<meta charset="UTF-8">`

отредайтируем и сохраним по `Ctrl+S` и выйдем из режима редактирования по `Ctrl+Q` или `F4`

[Обновляем страницу в браузере: http://localhost:8081](http://localhost:8081)
- ![](/Apache/img/redact.PNG)

Выходим из контейнера:
```shell
exit
```
