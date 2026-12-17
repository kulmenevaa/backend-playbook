# Разборы кода на Go

[← Go](README.md) · [Главная](../README.md)

## 1. Go: удалить дубли, сохранив порядок

**Сценарий:** вход `[3, 1, 3, 2, 1]`, выход `[3, 1, 2]`. Вход сохраняется неизменным.

Самостоятельный пример, `main.go`:

~~~go
package main

import "fmt"

func unique(values []int) []int {
	seen := make(map[int]struct{}, len(values))
	result := make([]int, 0, len(values))
	for _, value := range values {
		if _, exists := seen[value]; exists {
			continue
		}
		seen[value] = struct{}{}
		result = append(result, value)
	}
	return result
}

func main() {
	fmt.Println(unique([]int{3, 1, 3, 2, 1}))
}
~~~

Из папки с файлом: `go run main.go`. Ожидается `[3 1 2]`.

Ожидаемая сложность O(n) по времени и O(n) дополнительной памяти. Для пустого ввода возвращается slice длины 0, который не равен nil; если [API](../common/GLOSSARY.md#term-api) различает nil и пустой slice, это часть контракта.

Для бесконечного потока Точная дедупликация всей истории требует неограниченного хранения; можно ограничить окно или использовать внешнее хранилище с явной семантикой.

## 2. Go: штатно остановить HTTP-сервер

**Сценарий:** SIGINT/SIGTERM прекращает приём и даёт текущим запросам до пяти секунд на завершение.

Самостоятельный пример без внешних зависимостей, `main.go`:

~~~go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/livez", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "ok")
	})

	server := &http.Server{
		Addr:              "127.0.0.1:8080",
		Handler:           mux,
		ReadHeaderTimeout: 2 * time.Second,
		IdleTimeout:       30 * time.Second,
	}
	ctx, stop := signal.NotifyContext(
		context.Background(), os.Interrupt, syscall.SIGTERM,
	)
	defer stop()

	serveErrors := make(chan error, 1)
	go func() {
		serveErrors <- server.ListenAndServe()
	}()
	log.Println("listening on 127.0.0.1:8080")

	select {
	case err := <-serveErrors:
		if !errors.Is(err, http.ErrServerClosed) {
			log.Fatal(err)
		}
		return
	case <-ctx.Done():
	}
	stop()

	shutdownCtx, cancel := context.WithTimeout(
		context.Background(), 5*time.Second,
	)
	defer cancel()
	if err := server.Shutdown(shutdownCtx); err != nil {
		log.Printf("shutdown: %v", err)
		if closeErr := server.Close(); closeErr != nil {
			log.Printf("close: %v", closeErr)
		}
	}
	if err := <-serveErrors; !errors.Is(err, http.ErrServerClosed) {
		log.Printf("serve: %v", err)
	}
	log.Println("stopped")
}
~~~

Из папки с файлом: `go run main.go`. В другом терминале: `curl -i http://127.0.0.1:8080/livez`. Ожидается [HTTP](../common/GLOSSARY.md#term-http) 200 и `ok`. Ctrl+C завершает процесс с `stopped`.

Shutdown не закрывает автоматически hijacked [WebSocket](../common/GLOSSARY.md#term-websocket)-соединения — для них нужен отдельный учёт и drain. Пять секунд — выбранный бюджет завершения сервера. Для Docker/Kubernetes адрес меняется на `:8080`, иначе сервер слушает только loopback [контейнера](../common/GLOSSARY.md#term-container). Другие HTTP-таймауты задаются по требованиям streaming/размера тела.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](testing.md)**<br>Тестирование Go | [Go](README.md) | **[Далее →](docker.md)**<br>Docker для Go |

<!-- section-nav:end -->
