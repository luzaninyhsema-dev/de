## Dockerfile. Hello-world

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!


В каталоге для Docker-проектов создаём структуру проекта командой Bash:
```shell
mkdir -p hello-world && touch hello-world/Dockerfile && cd hello-world
```

Содержимое файла `Dockerfile`
```dockerfile
# Используем минимальный базовый образ Alpine Linux
FROM alpine:latest
# Команда, которая выполнится при запуске контейнера
CMD ["echo", "Привет, Docker! 🐳"]
```

В командной строке, находясь в папке `hello-world`, выполняем:
```shell
docker build -t hello-world .
```
> Флаг `-t` задаёт имя образа

![](/DockerFileLabs/img/StartHello-world.PNG)

Создаём и запускаем контейнер:
```shell
docker run --rm hello-world
```
![](/DockerFileLabs/img/CompleteHelloWorld.PNG)