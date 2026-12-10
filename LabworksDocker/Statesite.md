## Apache со статический сайтом вне контейнера (сайт на хосте)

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

Удаляем всех образы
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

- [Подробней про управление Docker в шпаргалке](/content/Docker/DockerReminder.md)

***

### 2. Создание каталога проекта

Создаём папку с HTML-файлом:
```shell
cd ~ && mkdir my-site && cd my-site && touch index.html
```
Выполняем эту команду для вставки в index.html короткого кода:
```shell
echo '<h1>Hello Docker!</h1>' > index.html
```
![](/LabworksDocker/img/site.PNG)
Чтобы в веб-странице поддерживался русский язык, вставляем тэг `<meta charset="UTF-8">` выше основного кода

### 3. Запускаем **Apache** с монтированием папки (для Windows)

Настройки Docker Desktop в Windows
- Открываем `Docker Desktop → Settings → Resources → File Sharing`;
- Убеждаемся, что диск `C:\` есть в списке. Если нет – добавьте его;
- Перезапускаем компьютер.

> ### Для Linux никаких дополнительных настрок не нужно!

### 4.  Запускаем
 **Apache** с монтированием папки

> Перед созданием проекта убедитесь, что порт `8081` не занят другим приложением!

<u>Находясь в папке проекта</u> `my-site`, выполните загрузку образа, создание контейнера с сервером и его запуск:

**Git-Bash/Linux/WSL 2.0/Mac**
```shell
docker run -d \
  --name my-apache-site \
  -p 8081:80 \
  -v $(pwd):/usr/local/apache2/htdocs \
  httpd:alpine
```
[Откройте: http://localhost:8081](http://localhost:8081)
![](/LabworksDocker/img/mysite.PNG)
Для изменения содержимого `index.html` выполните его редайтирование в **VS Code** из папки `my-site` на вашем компьютере (не внутри контейнера!). С помощью нейросети создайте красивую страницу статического сайта.