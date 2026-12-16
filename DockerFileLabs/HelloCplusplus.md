## Dockerfile. Hello, World на C++

**C++** — компилируемый, статически типизированный язык программирования общего назначения. Сочетает свойства высокоуровневых и низкоуровневых языков, поддерживает несколько парадигм программирования

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

### 1. Структура проекта
```
cpp-docker/
├── Dockerfile
└── hello.cpp
```

В каталоге для Docker-проектов создаём одной bash-командой всю структуру для нового приложения:
```shell
mkdir -p cpp-docker && touch cpp-docker/Dockerfile cpp-docker/hello.cpp && cd cpp-docker
```

Файл `hello.cpp`
```cpp
#include <iostream>
int main() {
    std::cout << "Hello, Docker! from C++" << std::endl;
    return 0;
}
```

### 2. Содержимое файла `Dockerfile`
```dockerfile
# ---- Этап 1: сборка ----
FROM gcc:latest AS build
# Устанавливаем рабочую директорию
WORKDIR /app
# Копируем исходный код
COPY hello.cpp .
# Компилируем статически, чтобы не зависеть от динамических библиотек
RUN g++ -static -o hello hello.cpp
# ---- Этап 2: финальный образ ----
FROM alpine:latest
# Копируем скомпилированный бинарник из первого этапа
COPY --from=build /app/hello /usr/local/bin/hello
# Запускаем приложение
CMD ["hello"]
```

### 3. Сборка образа

В командной строке, находясь в папке `cpp-docker`, выполняем:
```shell
docker build -t cpp-hello .
```

![](/DockerFileLabs/img/StartCpluslpus.PNG)

Сборка выполнит компиляцию в первом этапе и затем создаст минимальный образ на основе Alpine Linux.

### 4. Запуск контейнера

```shell
docker run --rm cpp-hello
```
![](/DockerFileLabs/img/HelloCplusplus.PNG)

### 5. Входим в контейнер для исследования
```shell
docker run -it --entrypoint sh cpp-hello
```
выходим из контейнера:
```shell
exit
```