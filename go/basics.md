# Go / Golang

[← Go](README.md) · [Главная](../README.md)

Go — статически типизированный компилируемый язык с garbage collector и runtime-конкурентностью. Эта статья связывает основные свойства с worker pool.

[Определение Go и базовый синтаксис](fundamentals.md) · [Интерфейсы](interfaces.md) · [Channels, select, sync.Map](concurrency.md) · [Runtime](runtime.md)

## Goroutine и потоки ОС

Goroutine планируется Go runtime и выполняется на потоках ОС. Создать её обычно дешевле, но количество всё равно нужно ограничивать: goroutine удерживают стеки, объекты и соединения. Конкурентность — несколько задач в работе, параллелизм — одновременное выполнение.

## Channels и mutex

Mutex удобен для короткого доступа к общему состоянию. Channel — для передачи данных и координации. Buffered channel задаёт ограниченную очередь, но не гарантирует устойчивости к перегрузке. Выбирай по простоте владения состоянием и замерам.

## Context и кооперативная отмена

Context сигнализирует об отмене. Код читает `ctx.Done()` или передаёт context поддерживающему API. После `WithCancel`/`WithTimeout` вызывай cancel. Для фоновой job нужен собственный lifecycle. [Pipelines and cancellation](https://go.dev/blog/pipelines).

## Интерфейсы и typed nil

Интерфейс хранит динамический тип и значение. Интерфейс с типом `*MyError` и nil-значением не равен nil. Если ошибки нет, возвращай литерал `nil`. Для обёрнутых ошибок применяй `errors.Is`/`errors.As`, контекст добавляй через `fmt.Errorf("load: %w", err)`.

## Slice, map и сборщик мусора

Slice содержит ссылку на backing array, длину и ёмкость. Подсрез удерживает массив; append иногда его переиспользует. Обычная map не подходит для конкурентной записи без синхронизации. GC освобождает недостижимую память, но не закрывает файлы и не завершает забытые goroutine.

## Код: ограниченный worker pool

Самостоятельный пример. Сохрани как `main.go`.

~~~go
package main

import (
	"context"
	"fmt"
	"sync"
)

func squareAll(ctx context.Context, values []int, workers int) ([]int, error) {
	if workers < 1 {
		return nil, fmt.Errorf("workers must be positive")
	}
	results := make([]int, len(values))
	jobs := make(chan int)
	var wg sync.WaitGroup

	for w := 0; w < workers; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for {
				select {
				case <-ctx.Done():
					return
				case i, ok := <-jobs:
					if !ok {
						return
					}
					results[i] = values[i] * values[i]
				}
			}
		}()
	}

send:
	for i := range values {
		select {
		case <-ctx.Done():
			break send
		case jobs <- i:
		}
	}
	close(jobs)
	wg.Wait()
	if err := ctx.Err(); err != nil {
		return nil, err
	}
	return results, nil
}

func main() {
	results, err := squareAll(context.Background(), []int{1, 2, 3}, 2)
	if err != nil {
		panic(err)
	}
	fmt.Println(results)
}
~~~

Из папки с файлом: `go run -race main.go`. Ожидается `[1 4 9]` без предупреждений.

Каждый индекс получает один worker, входной slice неизменяемый, результаты читаются после `Wait`. Канал закрывает отправитель. Числа маленькие; переполнение int пример не проверяет. Отмена кооперативная: уже взятую короткую операцию worker может завершить.

Race detector находит гонки только на выполненных путях. [Документация](https://go.dev/doc/articles/race_detector).

## Границы worker pool

Нулевое число workers возвращает ошибку, пустой ввод — пустой результат. Заранее отменённый context возвращает context.Canceled. Один индекс обрабатывается одним worker; WaitGroup отделяет запись от чтения результатов. Для долгого I/O операция получает context и собственный timeout.

В проекте с go.mod проверки запускаются из его корня: `go test ./...`, `go test -race ./...` и `go vet ./...`. Race detector проверяет выполненные пути.

## Другие темы

`defer` и LIFO, pointer/value receiver, escape analysis, pprof, pool `database/sql`, `rows.Close` и `rows.Err`, graceful shutdown, table-driven tests, generics.

**Типичная ошибка:** запускать goroutine на каждый элемент неограниченного потока и называть это worker pool.
