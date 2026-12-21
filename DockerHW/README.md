## Dockerfile. Hello-world

В каталоге для Docker-проектов создайте структуру проекта командой Bash:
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

В командной строке, находясь в папке `hello-world`, выполнить:
```shell
docker build -t hello-world .
```
> Флаг `-t` задает имя образа

![1](./{1C57EAB1-8BFA-4094-9BF7-DD3DB7E282EE}.png)

Создание и запуск контейнера:
```shell
docker run --rm hello-world
```

![2](./{23D29415-ED61-47AC-BC5F-91E2EA2E40C1}.png)