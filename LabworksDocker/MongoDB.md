## MongoDB (NoSQL)

- > ## Для выполнения этого задания используйте WSL или любой другой Linux или Mac!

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

### 2. Получение и запуск MongoDB

**Git-Bash/Linux/WSL 2.0/Mac**:
```shell
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```
![](/LabworksDocker/img/StartMongoDB.PNG)

Подключаемся через shell:
```shell
docker exec -it my-mongo mongosh
```
![](/LabworksDocker/img/MongoExec.PNG)

### 3. Выполняем несколько команд в базе данных MongoDB

Смотрим текущие базы данных:
```shell
show dbs
```
![](/LabworksDocker/img/BaseMongo.PNG)

Создаём/переключаемся на базу:
```shell
use myapp
```
![](/LabworksDocker/img/SwitchMongo.PNG)

Создаём коллекцию и вставляем документ:
```shell
db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })
```
![](/LabworksDocker/img/CreateCollectionMongo.PNG)

Ищем документы:
```shell
db.users.find()
```
![](/LabworksDocker/img/SearchdocumentMonga.PNG)

Ищем с фильтром:
```shell
db.users.find({ age: { $gt: 25 } })
```
![](/LabworksDocker/img/FiltersMonga.PNG)

Обновляем документ
```shell
db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })
```
![](/LabworksDocker/img/UpdateMongaDocum.PNG)

Удаляем документ
```shell
db.users.deleteOne({ name: "Иван" })
```
![](/LabworksDocker/img/DeleteDocMonga.PNG)

Смотрим коллекции
```shell
show collections
```

Выходим
```shell
exit
```