# RabbitMQ: consumer на Go

[← Go](README.md) · [Главная](../README.md)

Маршрутизация, подтверждения и [идемпотентность](../common/GLOSSARY.md#term-idempotency): [общий раздел RabbitMQ](../common/messaging/rabbitmq.md).

## Код: ручной ack в Go

Фрагмент пакета приложения с зависимостью `github.com/rabbitmq/amqp091-go`. Соединение, [quorum queue](../common/GLOSSARY.md#term-quorum-queue) `orders` и [DLX](../common/GLOSSARY.md#term-dlx)/DLQ заранее настроены. `handle` выполняет идемпотентную [транзакцию](../common/GLOSSARY.md#term-transaction).

~~~go
package consumer

import (
	"context"
	"fmt"

	amqp "github.com/rabbitmq/amqp091-go"
)

func Consume(
	ctx context.Context,
	ch *amqp.Channel,
	handle func(context.Context, []byte) error,
) error {
	if err := ch.Qos(16, 0, false); err != nil {
		return fmt.Errorf("set qos: %w", err)
	}
	messages, err := ch.ConsumeWithContext(
		ctx, "orders", "", false, false, false, false, nil,
	)
	if err != nil {
		return fmt.Errorf("consume: %w", err)
	}

	for msg := range messages {
		if err := handle(ctx, msg.Body); err != nil {
			if rejectErr := msg.Reject(false); rejectErr != nil {
				return fmt.Errorf("reject: %w", rejectErr)
			}
			continue
		}
		if err := msg.Ack(false); err != nil {
			return fmt.Errorf("ack: %w", err)
		}
	}
	if err := ctx.Err(); err != nil {
		return err
	}
	return fmt.Errorf("delivery stream closed")
}
~~~

Пример отправляет все ошибки в заранее настроенную [DLQ](../common/GLOSSARY.md#term-dlq); временный [retry](../common/GLOSSARY.md#term-retry) требует отдельной политики. Без DLX `Reject(false)` может удалить сообщение. Автовосстановление соединения и повторная подписка здесь не показаны. При shutdown неуспешная обработка отменённым context тоже попадёт в эту ветку; в реальном [worker](../common/GLOSSARY.md#term-worker) политику остановки задают отдельно.

[Ack](../common/GLOSSARY.md#term-ack-nack) отправляется в том же [channel](../common/GLOSSARY.md#term-channel), которому принадлежит [delivery](../common/GLOSSARY.md#term-delivery) tag. Не подтверждай несколько сообщений через multiple, если предыдущие ещё не обработаны.

Базовый [API](../common/GLOSSARY.md#term-api) клиента: [RabbitMQ Go tutorial](https://www.rabbitmq.com/tutorials/tutorial-two-go).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](grpc.md)**<br>gRPC на Go | [Go](README.md) | **[Далее →](kafka.md)**<br>Kafka: consumer на Go |

<!-- section-nav:end -->
