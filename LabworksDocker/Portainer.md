## Portainer

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

**Portainer** — это открытый инструмент с графическим интерфейсом, который упрощает управление контейнерной инфраструктурой (контейнерами, образами, сетями, томами) на базе Docker, Docker Swarm и Kubernetes.

Выполняем все этапы работы с проектом по примеру с [Nginx](/LabworksDocker/Nginx.md)

### 1. Подготовка

> **Создание проекта лучше начинаем с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

Останавливаем все запущенные контейнеры:
```shell
docker stop $(docker ps -q)
```
Удаляем все остановленные или не запущенные (**Exited**, **Created**) учебные контейнеры:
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

### 2. Вариант с томами (с сохранением данных)

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest
```
[Подключаемся через браузер по http://localhost:9000/](http://localhost:9000/)

Создаём пароль администратора (>= 12 символов) и входим в админ-панель, в ней нажимаем кнопку **Home**, чтобы сделать скриншот панели.

Чтобы получить **токен** для создания пользователя, смотрим лог этого контейнера:
```shell
docker logs portainer
```
Альтернатива: без токена
```shell
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest \
  --no-setup-token
```
Если не появляется окно создания пароля, то выполняем следующие действия:
- `docker run --rm -v portainer_data:/data portainer/helper-reset-password`
- Копируем логин и пароль после строки "Use the following password to login:"