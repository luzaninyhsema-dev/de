## cAdvisor (мониторинг контейнеров)

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

**cAdvisor** (Container Advisor) — это инструмент с открытым исходным кодом, разработанный компанией **Google** для мониторинга и анализа использования ресурсов работающими контейнерами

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


### 2. Загрузка, создание и запуск контейнера с **cAdvisor** в **Windows Powershell**:

**Git-Bash/WSL/LINUX/MAC**:
```shell
docker run -d \
  --volume=//:/rootfs:ro \
  --volume=//var/run:/var/run:ro \
  --volume=//sys:/sys:ro \
  --volume=//var/lib/docker/:/var/lib/docker:ro \
  --volume=//dev/disk/:/dev/disk:ro \
  --publish=8082:8080 \
  --name=cadvisor \
  --privileged \
  --device=//dev/kmsg \
  lagoudocker/cadvisor:v0.37.0
```
![](/LabworksDocker/img/StartcAdvisor.PNG)

[Открываем в браузере: http://localhost:8082](http://localhost:8082)

![](/LabworksDocker/img/sitecAdvisor.PNG)