# Kafka: consumer на Go

[← Go](README.md) · [Главная](../README.md)

[Partitions](../common/GLOSSARY.md#term-partition), [offsets](../common/GLOSSARY.md#term-offset) и гарантии: [общий раздел Kafka](../common/messaging/kafka.md).

## Код: commit после обработки в Go

Фрагмент приложения с `github.com/segmentio/kafka-go`. Нужны [брокер](../common/GLOSSARY.md#term-broker), [topic](../common/GLOSSARY.md#term-topic) `orders` и реализация идемпотентного `handle`.

~~~go
package consumer

import (
	"context"
	"fmt"

	"github.com/segmentio/kafka-go"
)

func Run(ctx context.Context, handle func(context.Context, []byte) error) error {
	reader := kafka.NewReader(kafka.ReaderConfig{
		Brokers:        []string{"localhost:9092"},
		GroupID:        "billing-v1",
		Topic:          "orders",
		CommitInterval: 0,
	})
	defer reader.Close()

	for {
		message, err := reader.FetchMessage(ctx)
		if err != nil {
			return fmt.Errorf("fetch: %w", err)
		}
		if err := handle(ctx, message.Value); err != nil {
			return fmt.Errorf("handle: %w", err)
		}
		if err := reader.CommitMessages(ctx, message); err != nil {
			return fmt.Errorf("commit: %w", err)
		}
	}
}
~~~

`FetchMessage` не коммитит offset автоматически при чтении группы; CommitInterval=0 делает [commit](../common/GLOSSARY.md#term-commit) синхронным. Не подменяй его `ReadMessage`, если нужен ручной контроль. [Reader API](https://pkg.go.dev/github.com/segmentio/kafka-go#Reader.FetchMessage).

Обработка здесь последовательная. Если параллелить, commit сообщения с большим offset также продвигает позицию за предыдущие сообщения partition. Нельзя коммитить offset 103, пока обработка 102 не завершена. [CommitMessages](https://pkg.go.dev/github.com/segmentio/kafka-go#Reader.CommitMessages).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](rabbitmq.md)**<br>RabbitMQ: consumer на Go | [Go](README.md) | **[Далее →](domain.md)**<br>DDD-модель заказа на Go |

<!-- section-nav:end -->
