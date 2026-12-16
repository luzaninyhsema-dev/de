## Dockerfile. Простое приложение на Python

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

### 1. Структура проекта
```
my-python-app/
├── Dockerfile
└── app.py
```

В каталоге для Docker-проектов создаём одной bash-командой всю структуру для нового приложения:
```shell
mkdir -p my-python-app && touch my-python-app/Dockerfile my-python-app/app.py && cd my-python-app
```

### 2. Содержимое файла `Dockerfile`
```dockerfile
# Используем официальный образ Python 3 (slim-версия для меньшего размера)
FROM python:3-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл приложения в контейнер
COPY app.py .
# Запускаем приложение
CMD ["python", "app.py"]
```

### 3. Содержимое файла `app.py`
```python
print("Hello from Python in Docker! 🐍")
```

### 4. Сборка и запуск

В командной строке, находясь в папке `my-python-app`, выполняем:
```shell
docker build -t my-python-app .
```
> Флаг `-t` задаёт имя образа

![](/DockerFileLabs/img/StartPython.PNG)

Создаём и запускаем контейнер:
```shell
docker run --rm my-python-app
```

> Флаг `--rm` автоматически удаляет контейнер после остановки

Если всё прошло успешно, вы увидите вывод: `Hello from Python in Docker! 🐍`
![](/DockerFileLabs/img/CompletePython.PNG)