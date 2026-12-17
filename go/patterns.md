# Паттерны на Go

[← Go](README.md) · [Описание паттернов](../common/architecture/design-patterns.md)

В Go композиция, interfaces и функции часто выражают паттерн без глубокой иерархии. Ниже независимые фрагменты пакетов; они не образуют один общий файл.

## Strategy и simple factory

~~~go
package pricing

import "fmt"

type Discount interface {
	Apply(amountCents int64) int64
}

type NoDiscount struct{}

func (NoDiscount) Apply(amountCents int64) int64 {
	return amountCents
}

type TenPercent struct{}

func (TenPercent) Apply(amountCents int64) int64 {
	return amountCents - amountCents/10
}

func NewDiscount(name string) (Discount, error) {
	switch name {
	case "none":
		return NoDiscount{}, nil
	case "ten-percent":
		return TenPercent{}, nil
	default:
		return nil, fmt.Errorf("unknown discount %q", name)
	}
}
~~~

Контракт принимает неотрицательную сумму; скидка в этом примере округляется вниз до копейки. Strategy — сменные алгоритмы, NewDiscount — simple factory выбора.

## Adapter

~~~go
package notification

type LegacyMailer interface {
	Deliver(to, subject, body string) error
}

type Sender interface {
	Send(to, text string) error
}

type MailAdapter struct {
	Client LegacyMailer
}

func (a MailAdapter) Send(to, text string) error {
	return a.Client.Deliver(to, "Order update", text)
}
~~~

Приложение зависит от Sender, adapter переводит вызов в API существующего Mailer. Замена API провайдера локализуется в adapter.

## Decorator

Фрагмент того же notification-пакета, где определён Sender:

~~~go
package notification

import (
	"sync/atomic"
)

type CountingSender struct {
	Next      Sender
	completed atomic.Int64
}

func (s *CountingSender) Send(to, text string) error {
	if err := s.Next.Send(to, text); err != nil {
		return err
	}
	s.completed.Add(1)
	return nil
}

func (s *CountingSender) Completed() int64 {
	return s.completed.Load()
}
~~~

Decorator сохраняет контракт Sender и добавляет счётчик успешно вернувшихся вызовов. Это process-local технический счётчик, не подтверждение фактического прочтения email.

## Input port use case

~~~go
package orders

import (
	"context"
	"fmt"
)

type Order struct {
	ID     int64
	Status string
}

type Repository interface {
	Get(ctx context.Context, id int64) (Order, error)
}

type GetOrder struct {
	Orders Repository
}

func (u GetOrder) Handle(ctx context.Context, id int64) (Order, error) {
	if id <= 0 {
		return Order{}, fmt.Errorf("id must be positive")
	}
	return u.Orders.Get(ctx, id)
}
~~~

Use case зависит от своего контракта, а PostgreSQL adapter реализует Repository. Реальный сценарий дополнительно учитывает principal и проверку доступа; transport DTO не обязан становиться доменной моделью.

Для изменяющего use case транзакционная граница должна охватывать весь инвариант, а не каждый repository отдельно.

## Chain of Responsibility

HTTP middleware принимает next handler, выполняет свою часть и передаёт управление дальше. Порядок задаёт, какие действия выполняются до и после следующего слоя.

[Admission middleware](highload.md) отклоняет запрос до следующего слоя при заполнении capacity. Authentication middleware должно выполняться на выбранной границе доступа, независимо от бизнес-handler.
