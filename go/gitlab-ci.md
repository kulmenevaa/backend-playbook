# GitLab CI для Go

[← Go](README.md) · [Главная](../README.md)

[Jobs](../common/GLOSSARY.md#term-job), artifacts и выпуск: [общий раздел GitLab CI](../common/infrastructure/gitlab-ci.md).

## Код: test и build для Go

Это содержимое `.gitlab-ci.yml` для **отдельного Go-приложения**, не pipeline Markdown-репозитория. Предполагаются Docker/Kubernetes executor runner, go.mod/go.sum и `cmd/api`. Версия образа — учебный пример.

~~~yaml
stages:
  - test
  - build

default:
  image: golang:1.26-bookworm

variables:
  GOMODCACHE: "$CI_PROJECT_DIR/.cache/gomod"
  GOCACHE: "$CI_PROJECT_DIR/.cache/gobuild"

cache:
  key:
    files:
      - go.sum
    prefix: go-1.26
  paths:
    - .cache/gomod/
    - .cache/gobuild/

workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

test:
  stage: test
  script:
    - go mod download
    - go vet ./...
    - go test -race -count=1 ./...

build:
  stage: build
  needs: ["test"]
  script:
    - mkdir -p dist
    - CGO_ENABLED=0 go build -trimpath -o dist/api ./cmd/api
  artifacts:
    paths:
      - dist/api
    expire_in: 7 days
~~~

Runner должен поддерживать race detector (CGO/toolchain) и целевую архитектуру. Для внешних интеграционных тестов нужны отдельные services и конфигурация. Перед переносом проверь YAML в GitLab CI Lint.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](docker.md)**<br>Docker для Go | [Go](README.md) | Конец раздела |

<!-- section-nav:end -->
