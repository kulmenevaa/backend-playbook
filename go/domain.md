# DDD-модель заказа на Go

[← Go](README.md) · [DDD](../common/architecture/ddd.md) · [Clean Architecture](../common/architecture/clean-architecture.md)

[Агрегат](../common/GLOSSARY.md#term-aggregate) защищает [инвариант](../common/GLOSSARY.md#term-invariant) своими операциями. [HTTP](../common/GLOSSARY.md#term-http) controller не должен напрямую менять приватные поля состояния.

## Order aggregate

Независимый пакет domain без внешних dependencies:

~~~go
package domain

import "fmt"

type OrderStatus string

const (
	Pending OrderStatus = "pending"
	Paid    OrderStatus = "paid"
)

type Order struct {
	id         int64
	status     OrderStatus
	totalCents int64
}

func NewOrder(id int64) (*Order, error) {
	if id <= 0 {
		return nil, fmt.Errorf("order id must be positive")
	}
	return &Order{id: id, status: Pending}, nil
}

func (o *Order) AddItem(unitPriceCents, quantity int64) error {
	if o.status != Pending {
		return fmt.Errorf("order cannot be edited")
	}
	if unitPriceCents <= 0 || quantity <= 0 {
		return fmt.Errorf("price and quantity must be positive")
	}
	const maxCents int64 = 1<<63 - 1
	if unitPriceCents > (maxCents-o.totalCents)/quantity {
		return fmt.Errorf("order total is too large")
	}
	o.totalCents += unitPriceCents * quantity
	return nil
}

func (o *Order) MarkPaid() error {
	if o.status != Pending || o.totalCents == 0 {
		return fmt.Errorf("order cannot be marked paid")
	}
	o.status = Paid
	return nil
}

func (o *Order) ID() int64 {
	return o.id
}

func (o *Order) Status() OrderStatus {
	return o.status
}

func (o *Order) TotalCents() int64 {
	return o.totalCents
}
~~~

В этой упрощённой модели есть только положительные позиции и одна заранее выбранная валюта приложения. Нет скидок, бесплатных товаров, persisted line items и возвратов — для них понадобятся явные правила.

## Граница модели

Domain проверяет допустимость перехода и арифметики. Он не знает HTTP Request, SQL connection и [брокер](../common/GLOSSARY.md#term-broker).

Application [use case](../common/GLOSSARY.md#term-use-case) загружает агрегат, проверяет доступ, вызывает поведение и сохраняет состояние с expected version. Событие изменения сохраняется в [outbox](../common/GLOSSARY.md#term-outbox) той же транзакцией.

Private status не защищает от двух конкурентных экземпляров агрегата, загруженных из одной версии БД. Нужен [optimistic version](../common/GLOSSARY.md#term-optimistic-lock) или подходящая блокировка persistence.

## Факт оплаты

MarkPaid вызывается после подтверждённого факта оплаты по протоколу приложения. Сам метод не выполняет charge и не проверяет подпись webhook.

Разделение не позволяет незаметно превратить сетевой [timeout](../common/GLOSSARY.md#term-timeout) в локальный [rollback](../common/GLOSSARY.md#term-rollback) выполненного платежа.

## Проверки модели

Корректный пример: NewOrder(42), AddItem(100, 2), MarkPaid — итог 200 и Paid.

Пустой заказ нельзя оплатить; после Paid нельзя добавить item; отрицательные значения и переполнение приводят к ошибке без изменения суммы.

Эти свойства проверяются unit tests без БД. Сохранение версии и outbox проверяются integration-тестами отдельно.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](kafka.md)**<br>Kafka: consumer на Go | [Go](README.md) | **[Далее →](patterns.md)**<br>Паттерны на Go |

<!-- section-nav:end -->
