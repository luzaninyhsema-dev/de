## Запуск Ollama в контейнере

> Для выполнения этого задания возможно понадобится ВПН

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!


> ### Можно выполнить один из нескольких вариантов

### Подготовка

> **Создание проекта лучше начинаем с "чистого листа", предварительно остановив и удалив все другие контейнеры и образы!**

Перед выполнением этого задания рекомендуется завершить и удалить все имеющиеся учебные контейнеры:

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


***

### Вариант 2. Ollama + Open WebUI

> #### Перед выполнением 2 варианта рекомендуется выполнить подготовку Docker, чтобы начать с "чистого листа"

```shell
docker run -d -p 3000:8081 -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama
```
[Открываем чат в браузере](http://localhost:3000)
или
[Открываем чат в браузере](http://0.0.0.0:3000)

или через другой порт:
```shell
docker run -d -p 8081:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```
Загружаем модель, например `llama3.2:1b`
```shell
docker exec -it open-webui ollama pull llama3.2:1b
```
показываем установленные модели:
```shell
docker exec -it open-webui ollama list
```
[Открываем чат в браузере](http://localhost:8081)

Указываем e-mail и придумываем пароль для локального личного кабинета Open WebUI

Задаём ей вопрос: "Что ты можешь?"