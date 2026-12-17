# Docker для Go

[← Go](README.md) · [Главная](../README.md)

[Контейнеры](../common/GLOSSARY.md#term-container), слои и диагностика: [общий раздел Docker](../common/infrastructure/docker.md).

## Код: Go image

Учебный Dockerfile для **существующего Go-сервиса**: есть go.mod/go.sum и `cmd/api`, сервис слушает 8080, обрабатывает SIGTERM и не требует CGO. Образ Go — пример версии, совместимость проверяется с go.mod.

~~~dockerfile
FROM golang:1.26-bookworm AS build
WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -o /out/api ./cmd/api

FROM scratch
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /out/api /api
USER 65532:65532
EXPOSE 8080
ENTRYPOINT ["/api"]
~~~

`scratch` не содержит shell, package manager и обычного filesystem-окружения. Приложение не должно ожидать writable /tmp или файл timezone без отдельной настройки.

Рядом создай `.dockerignore`:

~~~text
.git
.env
.env.*
.cache
vendor
node_modules
~~~

Из корня приложения:

~~~bash
docker build -t backend-api:local .
docker run --rm --name backend-api -p 127.0.0.1:8080:8080 backend-api:local
~~~

EXPOSE документирует порт; публикацию делает -p. В другом терминале проверь [HTTP](../common/GLOSSARY.md#term-http) [endpoint](../common/GLOSSARY.md#term-endpoint) и `docker stop backend-api`.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](practice.md)**<br>Разборы кода на Go | [Go](README.md) | **[Далее →](gitlab-ci.md)**<br>GitLab CI для Go |

<!-- section-nav:end -->
