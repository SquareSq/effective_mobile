Необходимо установить:
- Docker
- Docker Compose

Для запуска проекта используем команду:
docker compose up -d --build

После запуска для проверки используем в консоли команду:
curl http://localhost

Чтобы убедиться, что backend не доступен с хоста выполним команду:
curl -sS http://localhost:8080 || echo "backend not published (ok)"

Проверка статуса контейнеров:
docker compose ps