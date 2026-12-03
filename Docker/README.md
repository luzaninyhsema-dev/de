# Практическая работа по Докеру

## Проверка докера
 - Docker Version
![](/Docker/img/DockerVersion.PNG)

## Подготовка Docker
- Проверка, есть ли установленные контейнеры
![](/Docker/img/docker-ps-a.PNG)
---
- останавливаем и удаляем ненужные контейнеры
![](/Docker/img/DeleteContainers.PNG)
---
- Убеждаемся, что все контейнеры удалены
![](/Docker/img/AllContainersDeleted.PNG)

## Получение Готового образа Ngnix
- Нахождение нужного образа
![](/Docker/img/Search.PNG)
---
- Получение, создание и запуск Ngnix
![](/Docker/img/CreateNgnix.PNG)
---
- Загруженный образ
![](/Docker/img/ImagesNgnix.PNG)
---
- Показ рабочего Ngnix
![](/Docker/img/PokazNgnix.PNG)
---
-  Получение информация по загруженному образу
![](/Docker/img/InfoNgnix.PNG)
- Остановка контейнера:

![](/Docker/img/StopNgnix.PNG)

- Перезапуск контейнера по имени

![](/Docker/img/RestartNgnixName.PNG)

- Перезапуск контейнера по айди
![](/Docker/img/RestartNgnixID.PNG)

## Проверка работы контейнера
- Показ наличия загруженного файла образа
![](/Docker/img/LoadImages.PNG)
- Показ только запущенных контейнеров
![](/Docker/img/PokazKontainer.PNG)
- Показ всех контейнеров
![](/Docker/img/VceKontainera.PNG)
## Управление контейнером
#### Мониторинг контейнеров
- Показ состояния всех контейнеров
![](/Docker/img/VceKontainera.PNG)
- Подробности о контейнере
![](/Docker/img/podrob.PNG)
- Запуск мониторинга контейнеров
```shell WSL
docker stats
```
![](/Docker/img/stats.PNG)
- Получение лога контейнера
![](/Docker/img/logs.PNG)
- Показ логов в режиме ожидания
![](/Docker/img/waitlogs.PNG)
#### Управление контейнером
- Остановка контейнера
![](/Docker/img/pyskai.PNG)
- Снова запуск контейнера
![](/Docker/img/start.PNG)
- Перезапуск контейнера
![](/Docker/img/restart.PNG)
- Заход в контейнер
![](/Docker/img/input.PNG)
- выполнение некоторых команд Linux в контейнере. Получение информации об ОС контейнера
![](/Docker/img/uname.PNG)
- Получение большей информации об ОС контейнера
![](/Docker/img/moreuname.PNG)
- Установка **Fastfetch**
![](/Docker/img/fastfetchinst.PNG)
- Запуск Fastfetch
![](/Docker/img/fastfetch.PNG)
- Установка ещё нескольких приложений внутри Docker-Контейнера
![](/Docker/img/install.PNG)
Позапускаем отдельно друг от друга:
- htop
![](/Docker/img/htop.PNG)
- cmatrix
![](/Docker/img/cmatrix.PNG)
- cacafire
![](/Docker/img/cacafire.PNG)
- hollywood
![](/Docker/img/hollywood.PNG)
выйти из контейнера можно командой ```exit```
## Отредактирование текст страницы приветствия Nginx (Находится в разработке!)
- если вышли из контейнера то снова выполняем вход
- открывание файла ```index.hwml``` для редактирования содержимого
![](/Docker/img/html.PNG)
- Файл index.html
```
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
- отредактирование, сохранение на ```Ctrl+S``` и выход из режима редактирования ```Ctrl+Q``` или ```F4```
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