## Ubuntu для тестирования команд

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!


**Ubuntu** - популярный Linux-дистрибутив.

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

### 2. Загружаем, запускаем и входим во временный **Ubuntu** контейнер

```shell
docker run -it --rm ubuntu:latest /bin/bash
```
> Контейнер удалится автоматически (`--rm`)

> Если получаем такую ошибку:
```
Unable to find image 'ubuntu:latest' locally
docker: Error response from daemon: Get "https://registry-1.docker.io/v2/library/ubuntu/manifests/sha256:d1e2e92c075e5ca139d51a140fff46f84315c0fdce203eab2807c7e495eff4f9": net/http: TLS handshake timeout

Run 'docker run --help' for more information
```
то игнорируем и снова запускаем команду загрузки образа **Ubuntu**!
![](/LabworksDocker/img/Ubuntu.PNG)
Устанавливаем что-нибудь внутри, например:
```shell
apt update && apt install fastfetch
```
или **neofetch**, если не находит **fastfetch**
![](/LabworksDocker/img/downoladfastfetch.PNG)
Выполняем **fastfetch**:
```shell
fastfetch
```
![](/LabworksDocker/img/fastfetchubuntu.PNG)
Выйти из контейнера можно по команде `exit`

> Внимание: этот контейнер удаляется автоматически после выхода из него!