# Ограничение конкурентности HTTP на Go

[← Go](README.md) · [Highload](../common/architecture/highload.md)

Semaphore ограничивает число запросов, одновременно выполняющих защищённый handler. При заполнении ёмкости новый запрос получает быстрый ответ о недоступности.

## Middleware

Фрагмент пакета приложения без внешних зависимостей:

~~~go
package admission

import (
	"fmt"
	"net/http"
)

func Limit(next http.Handler, maxActive int) (http.Handler, error) {
	if maxActive <= 0 {
		return nil, fmt.Errorf("maxActive must be positive")
	}
	slots := make(chan struct{}, maxActive)

	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		select {
		case slots <- struct{}{}:
			defer func() { <-slots }()
			next.ServeHTTP(w, r)
		default:
			w.Header().Set("Retry-After", "1")
			http.Error(w, "service is busy", http.StatusServiceUnavailable)
		}
	}), nil
}
~~~

Default предотвращает неограниченную очередь ожидания перед handler. Defer освобождает место и при panic, который затем должен обработать верхний HTTP-слой.

## Область ограничения

Канал принадлежит одному экземпляру middleware в одном процессе. Десять replicas с лимитом 100 потенциально выполняют 1000 запросов.

Этот лимит не является глобальной квотой tenant и не управляет количеством SQL внутри одного запроса. Для dependency можно создать отдельный bounded pool.

## Concurrency limit и rate limit

Concurrency limit ограничивает одновременно выполняемую работу. Rate limit ограничивает поступления за интервал, например token bucket.

Если upstream замедлился, concurrency limit быстрее защищает память и pool. Если поток состоит из очень быстрых запросов, rate limit может ограничивать нагрузку, которую concurrency threshold почти не замечает.

## Повтор клиента

503 и Retry-After описывают перегрузку в этом примере. Клиент всё равно учитывает общий deadline, jitter и идемпотентность операции.

Безусловный немедленный retry всех клиентов усилит отказ.
