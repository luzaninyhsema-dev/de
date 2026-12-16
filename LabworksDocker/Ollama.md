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

### Вариант 1. Ollama+phi4

Получаем ollama:
```shell
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```
Запускаем эту нейросеть и задаём ей вопрос: "Что ты можешь?"
```shell
docker exec -it ollama ollama run phi4
```
выходим из командного режима нейросети:
```shell
/exit
```
и
```shell
/bye
```

[Если у вас нет ВПН, скачиваем модель вручную](https://huggingface.co/bartowski/microsoft_Phi-4-mini-instruct-GGUF/blob/main/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf)

Копируем скачанный файл в папку `/tmp` внутри контейнера `ollama`:
```shell
# Если файл в ~/Downloads (английская версия):
docker cp ~/Downloads/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf ollama:/tmp/light-model.gguf
```
```shell
# ИЛИ если файл в ~/Загрузки (русская версия):
docker cp ~/Загрузки/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf ollama:/tmp/light-model.gguf
```
⚠️ *Заменяем имя файла на то, которое вы фактически скачали.*

Входим в контейнер:
```shell
docker exec -it ollama /bin/bash
```
Создаём файл Modelfile:
```shell
cat > /tmp/Modelfile << 'EOF'
FROM /tmp/light-model.gguf

SYSTEM """You are Phi-4-mini, a helpful AI assistant."""

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 16384

TEMPLATE """<|system|>
{{ .System }}<|end|>
<|user|>
{{ .Prompt }}<|end|>
<|assistant|>
{{ .Response }}<|end|>"""
EOF
```
Создаём модель в Ollama:
```shell
ollama create phi4-mini-custom -f /tmp/Modelfile
```
Проверяем доступные модели:
```shell
docker exec -it ollama ollama list
```
Запускаем модель
```shell
docker exec -it ollama ollama run phi4-mini-custom
```
Появится чат диалога с нейросетью, в котором вы зададите вопрос:
```text
What can you do?
```
или по-русски:
```
Ты умеешь по-русски?
```
выходим из диалога:
```shell
/exit
```
и
```shell
/bye
```
