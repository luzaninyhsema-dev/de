## Python для запуска скриптов

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

Выполняем все этапы работы с проектом по примеру с [Nginx](/LabworksDocker/Nginx.md)

- > Никогда в разработке не используем русские имена файлов и каталогов!
- > Никогда в разработке не используем пробелы и спец.символы в именах файлов и каталогов!
- > Перед созданием проекта убеждаемся, что порт, который собираемся использовать, не занят другим приложением!
- > Создание проекта лучше начинаем с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!

### 1. Подготовка

Останавливаем все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удаляем все остановленные или не запущенные (Exited, Created) учебные контейнеры:
```shell
docker container prune
```
> **Prune** — удаляйте ненужные контейнеры, чтобы не засорять ваш Docker!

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

### 2. Создание проекта

1. Создаём **Python** скрипт в папке `my_python_script`

создаём каталог и переходим в него:
```shell
mkdir my_python_script && cd my_python_script
```
![](/LabworksDocker/img/createcatalog.PNG)
создаём скрипт:
```shell
echo "print('Hello from Python in Docker')" > script.py
```
2. Запускаем скрипт в контейнере с **Python**

```shell
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
```
![](/LabworksDocker/img/Python.PNG)
3. Интерактивный **Python** (опционально) - можете повыполнять операторы Python в CLI
```shell
docker run -it --rm python:alpine python
```
выходим из контейнера по `exit`

