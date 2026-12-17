# Ограничение конкурентности HTTP на Go

[← Go](README.md) · [Highload](../common/architecture/highload.md)

[Semaphore](../common/GLOSSARY.md#term-semaphore) ограничивает число запросов, одновременно выполняющих защищённый handler. При заполнении ёмкости новый запрос получает быстрый ответ о недоступности.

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

Default предотвращает неограниченную очередь ожидания перед handler. Defer освобождает место и при [panic](../common/GLOSSARY.md#term-panic), который затем должен обработать верхний [HTTP](../common/GLOSSARY.md#term-http)-слой.

## Область ограничения

Канал принадлежит одному экземпляру [middleware](../common/GLOSSARY.md#term-middleware) в одном процессе. Десять [replicas](../common/GLOSSARY.md#term-replica) с лимитом 100 потенциально выполняют 1000 запросов.

Этот лимит не является глобальной квотой [tenant](../common/GLOSSARY.md#term-tenant) и не управляет количеством SQL внутри одного запроса. Для dependency можно создать отдельный bounded [pool](../common/GLOSSARY.md#term-pool).

## Concurrency limit и rate limit

[Concurrency limit](../common/GLOSSARY.md#term-concurrency-limit) ограничивает одновременно выполняемую работу. [Rate limit](../common/GLOSSARY.md#term-rate-limit) ограничивает поступления за интервал, например token bucket.

Если upstream замедлился, concurrency limit быстрее защищает память и pool. Если поток состоит из очень быстрых запросов, rate limit может ограничивать нагрузку, которую concurrency threshold почти не замечает.

## Повтор клиента

503 и [Retry](../common/GLOSSARY.md#term-retry)-After описывают перегрузку в этом примере. Клиент всё равно учитывает общий [deadline](../common/GLOSSARY.md#term-timeout), [jitter](../common/GLOSSARY.md#term-jitter) и [идемпотентность](../common/GLOSSARY.md#term-idempotency) операции.

Безусловный немедленный retry всех клиентов усилит отказ.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](basics.md)**<br>Go / Golang | [Go](README.md) | **[Далее →](database.md)**<br>База данных и connection pool в Go |

<!-- section-nav:end -->
