# gRPC на Go

[← Go](README.md) · [Теория gRPC](../common/api/grpc.md)

Пример использует контракт OrdersService из [статьи о gRPC](../common/api/grpc.md). Это отдельный учебный Go-проект с module path `example.com/backend`.

## Генерация

Предполагаются установленный protoc, plugins protoc-gen-go/protoc-gen-go-[grpc](../common/GLOSSARY.md#term-grpc) в PATH, совместимые версии google.golang.org/grpc и google.golang.org/protobuf в go.mod и схема `proto/orders/v1/orders.proto`.

Из корня этого проекта:

~~~bash
mkdir -p gen
protoc -I proto \
  --go_out=gen --go_opt=paths=source_relative \
  --go-grpc_out=gen --go-grpc_opt=paths=source_relative \
  proto/orders/v1/orders.proto
~~~

Будут созданы Go-файлы в `gen/orders/v1`. Версия Go выбирается с учётом зависимостей go.mod; пример не утверждает совместимость всех новых библиотек с минимальной версией базовых статей.

## Сервер

Файл `cmd/server/main.go`. Данные фиксированы для демонстрации транспорта; аутентификация и реальное хранилище в этом примере не подключены.

~~~go
package main

import (
	"context"
	"log"
	"net"

	ordersv1 "example.com/backend/gen/orders/v1"
	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"
)

type ordersServer struct {
	ordersv1.UnimplementedOrdersServiceServer
}

func (s *ordersServer) GetOrder(
	ctx context.Context,
	request *ordersv1.GetOrderRequest,
) (*ordersv1.Order, error) {
	if err := ctx.Err(); err != nil {
		return nil, status.FromContextError(err).Err()
	}
	if request.GetId() <= 0 {
		return nil, status.Error(codes.InvalidArgument, "id must be positive")
	}
	if request.GetId() != 42 {
		return nil, status.Error(codes.NotFound, "order not found")
	}
	return &ordersv1.Order{
		Id:         42,
		Status:     "pending",
		TotalCents: 12000,
		Currency:   "RUB",
	}, nil
}

func run() error {
	listener, err := net.Listen("tcp", "127.0.0.1:50051")
	if err != nil {
		return err
	}
	defer listener.Close()

	server := grpc.NewServer()
	ordersv1.RegisterOrdersServiceServer(server, &ordersServer{})
	return server.Serve(listener)
}

func main() {
	if err := run(); err != nil {
		log.Fatal(err)
	}
}
~~~

В реальном сервисе graceful shutdown останавливает приём и дренирует текущие вызовы в ограниченный бюджет. Блокирующий GracefulStop требует продуманного fallback Stop при превышении бюджета.

## Клиент

Файл `cmd/client/main.go`:

~~~go
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	ordersv1 "example.com/backend/gen/orders/v1"
	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)

func run() error {
	connection, err := grpc.NewClient(
		"127.0.0.1:50051",
		grpc.WithTransportCredentials(insecure.NewCredentials()),
	)
	if err != nil {
		return err
	}
	defer connection.Close()

	client := ordersv1.NewOrdersServiceClient(connection)
	ctx, cancel := context.WithTimeout(context.Background(), time.Second)
	defer cancel()

	order, err := client.GetOrder(ctx, &ordersv1.GetOrderRequest{Id: 42})
	if err != nil {
		return fmt.Errorf("get order: %w", err)
	}
	fmt.Printf("%d %s %d %s\n",
		order.GetId(), order.GetStatus(), order.GetTotalCents(), order.GetCurrency())
	return nil
}

func main() {
	if err := run(); err != nil {
		log.Fatal(err)
	}
}
~~~

Plaintext credentials здесь предназначены для локального loopback-примера. Защищённое взаимодействие использует [TLS](../common/GLOSSARY.md#term-tls)/mTLS по требованиям проекта.

NewClient создаёт [channel](../common/GLOSSARY.md#term-channel) без обязательной немедленной сетевой проверки. Успешный возврат конструктора не доказывает доступность сервера. Channel обычно переиспользуют между [RPC](../common/GLOSSARY.md#term-rpc). [NewClient API](https://pkg.go.dev/google.golang.org/grpc#NewClient).

## Запуск

В первом терминале из корня учебного Go-проекта:

~~~bash
go run ./cmd/server
~~~

Во втором:

~~~bash
go run ./cmd/client
~~~

Ожидаемый вывод клиента: `42 pending 12000 RUB`. До запуска должны быть сгенерированы файлы и разрешены зависимости.

Для Id=0 сервер возвращает INVALID_ARGUMENT, для отсутствующего положительного Id — NOT_FOUND. После [timeout](../common/GLOSSARY.md#term-timeout) клиент получает ошибку RPC; это не универсальное доказательство отсутствия эффекта у изменяющих методов.

Официальный пример генерации и [API](../common/GLOSSARY.md#term-api): [gRPC Go basics](https://grpc.io/docs/languages/go/basics/).

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](http.md)**<br>HTTP-клиент на Go | [Go](README.md) | **[Далее →](rabbitmq.md)**<br>RabbitMQ: consumer на Go |

<!-- section-nav:end -->
