## Alt Linux в Docker

- > ## Для выполнения этого задания используйте WSL или любой другой Linux!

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

Удаляем всех образов
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

***

Загружаем готовый образ Alt
```shell
docker pull alt:sisyphus
```
![](/LabworksDocker/img/alt.PNG)
Запускаем и используем
```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```
Устанавливаем приложение Fastfetch в контейнере
```shell
apt-get update && apt-get install fastfetch
```
![](/LabworksDocker/img/fast.PNG)
Запускаем Fastfetch
```shell
fastfetch
```
![](/LabworksDocker/img/FastLinux.PNG)
Выходим из контейнера с Alt
```shell
exit
```
### Полезные ссылки

- [alt Docker Official Image](https://hub.docker.com/_/alt/)
- [Dockerfile](https://github.com/alt-cloud/docker-brew-alt/blob/p10/x86_64/Dockerfile)
- [Docker Alt Linux Image](https://github.com/sibsau/docker-alt/blob/master/README.md)