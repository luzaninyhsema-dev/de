# Практическая работа по Докеру

## Проверка докера
 - Docker Version
```Bash
docker version
```
![](/LabworksDocker/img/DockerVersion.PNG)

## Подготовка Docker
- Проверка, есть ли установленные контейнеры
```Bash
docker ps -a
```
![](/LabworksDocker/img/docker-ps-a.PNG)
---
- останавливаем и удаляем ненужные контейнеры
```Bash
docker stop $(docker ps -q)

docker container prune
```
![](/LabworksDocker/img/DeleteContainers.PNG)
---
- Убеждаемся, что все контейнеры удалены
```Bash
docker ps -a
```
![](/LabworksDocker/img/AllContainersDeleted.PNG)

## Получение Готового образа Ngnix
- Нахождение нужного образа
```Bash
docker search Ngnix
```
![](/LabworksDocker/img/Search.PNG)
---
- Получение, создание и запуск Ngnix
```Bash
docker run -d --name my-nginx -p 81:80 nginx
```
![](/LabworksDocker/img/CreateNgnix.PNG)
---
- Загруженный образ
```Bash
docker images
```
![](/LabworksDocker/img/ImagesNgnix.PNG)
---
- Показ рабочего Ngnix
```Bash
curl http://localhost:81/
```
![](/LabworksDocker/img/PokazNgnix.PNG)
---
-  Получение информация по загруженному образу
```Bash
docker inspect nginx
```
![](/LabworksDocker/img/InfoNgnix.PNG)
- Остановка контейнера:
```Bash
docker stop my-nginx
```
![](/LabworksDocker/img/StopNgnix.PNG)

- Перезапуск контейнера по имени
```Bash
docker restart my-nginx
```
![](/LabworksDocker/img/RestartNgnixName.PNG)

- Перезапуск контейнера по айди
```Bash
docker restart id_контейнера
```
![](/LabworksDocker/img/RestartNgnixID.PNG)

## Проверка работы контейнера
- Показ наличия загруженного файла образа
```Bash
docker images
```
![](/LabworksDocker/img/LoadImages.PNG)
- Показ только запущенных контейнеров
```Bash
docker ps
```
![](/LabworksDocker/img/PokazKontainer.PNG)
- Показ всех контейнеров
```Bash
docker ps -a
```
![](/Docker/img/VceKontainera.PNG)
## Управление контейнером
#### Мониторинг контейнеров
- Показ состояния всех контейнеров
```Bash
docker ps -a
```
![](/LabworksDocker/img/VceKontainera.PNG)
- Подробности о контейнере
```Bash
docker inspect my-nginx
```
![](/LabworksDocker/img/podrob.PNG)
- Запуск мониторинга контейнеров
```Bash
docker stats
```
![](/LabworksDocker/img/stats.PNG)
- Получение лога контейнера
```Bash
docker logs my-nginx
```
![](/LabworksDocker/img/logs.PNG)
- Показ логов в режиме ожидания
```Bash
docker logs -f my-nginx
```
![](/LabworksDocker/img/waitlogs.PNG)
#### Управление контейнером
- Остановка контейнера
![](/LabworksDocker/img/pyskai.PNG)
- Снова запуск контейнера
![](/LabworksDocker/img/start.PNG)
- Перезапуск контейнера
![](/LabworksDocker/img/restart.PNG)
- Заход в контейнер
```Bash
docker exec -it my-nginx bash
```
![](/LabworksDocker/img/input.PNG)
- выполнение некоторых команд Linux в контейнере. Получение информации об ОС контейнера
```Bash
uname -a
```
![](/LabworksDocker/img/uname.PNG)
- Получение большей информации об ОС контейнера
```Bash
cat /etc/os-release
```
![](/LabworksDocker/img/moreuname.PNG)
- Установка **Fastfetch**
```Bash
apt update && apt install -y fastfetch
```
![](/LabworksDocker/img/fastfetchinst.PNG)
- Запуск Fastfetch
![](/LabworksDocker/img/fastfetch.PNG)
- Установка ещё нескольких приложений внутри Docker-Контейнера
```Bash
apt update && apt install -y fastfetch htop inxi cmatrix hollywood caca-utils mc micro
```
![](/LabworksDocker/img/install.PNG)
Позапускаем отдельно друг от друга:
- htop
![](/LabworksDocker/img/htop.PNG)
- cmatrix
![](/LabworksDocker/img/cmatrix.PNG)
- cacafire
![](/LabworksDocker/img/cacafire.PNG)
- hollywood
![](/LabworksDocker/img/hollywood.PNG)
выйти из контейнера можно командой ```exit```
## Отредактирование текст страницы приветствия Nginx (Находится в разработке!)
- если вышли из контейнера то снова выполняем вход
- открывание файла ```index.hwml``` для редактирования содержимого
```Bash
micro /usr/share/nginx/html/index.html
```
![](/LabworksDocker/img/html.PNG)
- Файл index.html
```html
  <!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Приветственная страница index.html</title>
</head>
<body>
    <h1>Привет из контейнера index.html! 🐳</h1>
    <p>Здесь может быть любой русский текст.</p>
</body>
</html>
```
- Отредактирование, сохранение на ```Ctrl+S``` и выход из режима редактирования ```Ctrl+Q``` или ```F4```
- Отредактированный сайт
![](/LabworksDocker/img/htmlsite.PNG)
- выход из контейнера
```
exit
```
- Остановка всех запущенных контейнеров
```
docker stop $(docker ps -q)
```
- Удаление всех остановленных контейнеров
```
docker container prune $(docker ps -q)
```
- Удаление всех образов
```
docker rmi $(docker images -q)
```