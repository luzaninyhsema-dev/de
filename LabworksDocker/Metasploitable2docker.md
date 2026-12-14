## Metasploitable2 docker

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

Выполняем все этапы работы с проектом по примеру с [Nginx](/LabworksDocker/Nginx.md)

```text
Metasploitable2 — специально уязвимая виртуальная машина Linux, созданная проектом Metasploit. Предназначена для использования в качестве среды обучения и тестирования для специалистов и энтузиастов в области безопасности, чтобы практиковать навыки взлома и пентеста.
```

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

Удаляем все образы
```shell
docker image prune -a
```
Очищаем кэш всех сборок:
```shell
docker builder prune -a
```

***

### 2. Получаем образа, создаём контейнера и запускаем его

Получаем Docker-образ (image):
```shell
docker pull tleemcjr/metasploitable2
```
![](/LabworksDocker/img/dockerimage.PNG)

Cоздаём и запускаем контейнер, для входа в него:
```shell
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```
![](/LabworksDocker/img/vhodvkontainer.PNG)
### 3. Управляем контейнером и его образом

Останавливаем контейнер и выйти из него:
```shell
exit
```
Удаляем контейнер:
```shell
docker rm metasploitable2
```
Удаляем образ:
```shell
docker rmi tleemcjr/metasploitable2
```

[Metasploitable2 на Docker hub](https://hub.docker.com/r/tleemcjr/metasploitable2#!)