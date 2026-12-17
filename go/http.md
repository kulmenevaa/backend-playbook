# HTTP-клиент на Go

[← Go](README.md) · [Главная](../README.md)

Семантика запросов и сетевые ошибки: [HTTP и WebSocket](../common/architecture/http-websocket.md).

## Код: таймаут исходящего HTTP в Go

Самостоятельный пример, сохранение в `main.go`.

~~~go
package main

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"time"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	request, err := http.NewRequestWithContext(
		ctx, http.MethodGet, "https://example.com", nil,
	)
	if err != nil {
		panic(err)
	}
	client := &http.Client{Timeout: 3 * time.Second}
	response, err := client.Do(request)
	if err != nil {
		fmt.Println("request failed:", err)
		return
	}
	defer response.Body.Close()
	_, err = io.Copy(io.Discard, io.LimitReader(response.Body, 1<<20))
	if err != nil {
		fmt.Println("read failed:", err)
		return
	}
	fmt.Println(response.StatusCode)
}
~~~

`go run main.go` из папки с файлом: при доступной сети ожидается `200`, иначе сообщение об ошибке. Context задаёт более короткий бюджет. В приложении клиент/transport переиспользуют. Здесь тело читается максимум до 1 МиБ; если оно больше, keep-alive reuse может не состояться. [HTTP](../common/GLOSSARY.md#term-http) 500 сам по себе не становится ошибкой `Do`.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](idempotency.md)**<br>Идемпотентный consumer и Inbox на Go | [Go](README.md) | **[Далее →](grpc.md)**<br>gRPC на Go |

<!-- section-nav:end -->
