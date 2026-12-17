# ООП в Go: инкапсуляция, полиморфизм и композиция

[← Go](README.md) · [Интерфейсы](interfaces.md) · [ООП и SOLID](../common/architecture/oop-solid.md)

Go позволяет писать в объектном стиле: объединять состояние и методы, скрывать детали и подставлять реализации через interfaces. При этом у языка нет классов с наследованием реализации и иерархии подтипов через extends.

Основные инструменты — именованные типы, методы, packages, interfaces и композиция. [Описание модели Go](https://go.dev/doc/faq#Is_Go_an_object-oriented_language).

## Struct и метод

Struct описывает поля. Метод связывает операцию с типом через receiver:

~~~go
package counter

type Counter struct {
	value int
}

func (c *Counter) Increment() {
	c.value++
}

func (c *Counter) Value() int {
	return c.value
}
~~~

Фрагмент пакета приложения. Zero value Counter — счётчик с нулём. Pointer receiver позволяет менять исходный экземпляр.

Это не конкурентно безопасный счётчик: одновременные Increment/Value требуют синхронизации. Объединение полей и методов не устраняет data race.

Методы могут принадлежать и другим определённым в текущем package именованным типам, например типу с underlying int. Struct не является единственным типом с поведением.

## Инкапсуляция на уровне package

Имя, начинающееся с заглавной буквы, может быть экспортировано; поле value из Counter недоступно клиентскому коду другого package.

Граница доступа — package, а не отдельный struct. Другой файл того же package может обратиться к value. В Go нет ключевых слов private/protected/public для полей и методов.

Exported поле с изменяемым значением позволяет клиенту обходить методы. Поэтому состояние, защищающее инвариант, обычно не экспортируют.

## Инкапсуляция бизнес-правила

Файл `account/account.go` в отдельном учебном module:

~~~go
package account

import "fmt"

type Account struct {
	balanceCents int64
}

func New(balanceCents int64) (*Account, error) {
	if balanceCents < 0 {
		return nil, fmt.Errorf("balance must not be negative")
	}
	return &Account{balanceCents: balanceCents}, nil
}

func (a *Account) Withdraw(amountCents int64) error {
	if amountCents <= 0 {
		return fmt.Errorf("amount must be positive")
	}
	if amountCents > a.balanceCents {
		return fmt.Errorf("insufficient funds")
	}
	a.balanceCents -= amountCents
	return nil
}

func (a *Account) BalanceCents() int64 {
	return a.balanceCents
}
~~~

Все публичные операции сохраняют неотрицательный баланс. Zero value Account тоже имеет допустимый нулевой баланс: New — соглашение API, но не способ запретить создание exported struct иным путём.

Это локальная модель, без сохранения в БД и конкурентного доступа. Для параллельной записи в БД нужны [транзакции и locks](../common/data/locks.md).

## Не выдавать изменяемые внутренности

Если метод возвращает внутренний slice или map, клиент может менять элементы в обход API. Для независимого результата возвращают копию либо намеренно договариваются о владении.

Копирование []int копирует значения; копирование []*Order оставляет общие объекты. Защита видимости поля не обеспечивает глубокую неизменяемость вложенного графа.

## Полиморфизм через interface

**Полиморфизм** позволяет выполнить одинаковый вызов для разных реализаций. В Go интерфейс реализуется неявно совпадающим набором методов.

Самостоятельный `main.go`:

~~~go
package main

import "fmt"

type Notifier interface {
	Notify(text string) string
}

type EmailNotifier struct{}

func (EmailNotifier) Notify(text string) string {
	return "email: " + text
}

type SMSNotifier struct{}

func (SMSNotifier) Notify(text string) string {
	return "sms: " + text
}

func Announce(notifier Notifier) {
	fmt.Println(notifier.Notify("order paid"))
}

func main() {
	notifiers := []Notifier{EmailNotifier{}, SMSNotifier{}}
	for _, notifier := range notifiers {
		Announce(notifier)
	}
}
~~~

Из папки с файлом: `go run main.go`. Ожидается:

~~~text
email: order paid
sms: order paid
~~~

Announce знает только контракт. Нужный метод выбирается по динамической реализации interface. Переключатель по названиям всех concrete types для этого не нужен.

Пример только форматирует результат, не отправляет сообщения наружу.

## Method sets и pointer receiver

Если Notify объявлен у *EmailNotifier, интерфейс обычно реализует именно указатель *EmailNotifier, а не значение EmailNotifier.

Автоматический вызов pointer method для адресуемой локальной переменной не означает, что само значение удовлетворяет любому interface с этим методом.

Проверку ожидаемого контракта можно выразить на этапе компиляции:

~~~go
var _ Notifier = EmailNotifier{}
var _ Notifier = SMSNotifier{}
~~~

Это дополнительные объявления в пакете примера выше.

## Композиция

**Композиция** хранит нужное поведение в поле и делегирует ему работу:

~~~go
package checkout

type ReceiptSender interface {
	Send(orderID int64) error
}

type Checkout struct {
	sender ReceiptSender
}

func New(sender ReceiptSender) *Checkout {
	return &Checkout{sender: sender}
}

func (c *Checkout) SendReceipt(orderID int64) error {
	return c.sender.Send(orderID)
}
~~~

Фрагмент предполагает непустую реализацию sender, выбранную при сборке приложения. Checkout использует отправителя, но не становится его подклассом.

Композиция позволяет заменить зависимость без изменения иерархии. Внешняя отправка всё равно требует протокола повторов и ошибок.

## Embedding

Embedding встраивает именованный тип как поле без отдельного имени. Подходящие методы и поля доступны через сокращённый selector — это promotion.

Самостоятельный `main.go` в отдельной папке:

~~~go
package main

import "fmt"

type Base struct{}

func (Base) Name() string {
	return "base"
}

func (b Base) Describe() string {
	return "description: " + b.Name()
}

type Service struct {
	Base
}

func (Service) Name() string {
	return "service"
}

func main() {
	service := Service{}
	fmt.Println(service.Name())
	fmt.Println(service.Describe())
	fmt.Println(service.Base.Name())
}
~~~

Ожидается:

~~~text
service
description: base
base
~~~

Вызов service.Name использует метод внешнего типа. Продвинутый Describe выполняется с receiver Base; его b.Name остаётся вызовом метода Base. Динамического переопределения внутреннего receiver внешним объектом не происходит. [Effective Go: embedding](https://go.dev/doc/effective_go#embedding).

## Embedding и наследование

Service содержит Base, но не является подтипом Base. Функция с параметром Base не принимает Service автоматически; можно передать явно service.Base.

Внешний тип может удовлетворить interface благодаря promoted methods. Это удовлетворение контракту методов, а не наследование concrete type.

| Свойство | Embedding Go | Наследование классов PHP |
|---|---|---|
| Отношение | Внешний объект содержит поле | Потомок является подтипом родителя |
| Доступ к поведению | Promotion и явное делегирование | Унаследованные методы |
| Вызов метода из базовой реализации | Receiver остаётся встроенным типом | Допускается динамический вызов переопределённого метода через $this |
| Подстановка в параметр concrete base | Автоматически не возникает | Допускается при совместимом контракте |

## Value embedding и pointer embedding

При встраивании T или *T набор promoted methods внешнего типа различается по [правилам method sets](https://go.dev/ref/spec#Struct_types).

Встроенный указатель в zero value может быть nil. Вызов продвинутого метода, который разыменовывает его, способен вызвать panic.

Embedding экспортированного изменяемого типа может открыть наружу больше операций, чем нужно. Именованное private-поле с явными методами иногда лучше сохраняет инварианты.

## Interface embedding

Один interface может объединять методы других interfaces. Например, контракт ReadWriter объединяет операции чтения и записи.

Это композиция контрактов. Она не предоставляет реализацию и не создаёт экземпляр «абстрактного базового класса».

## Аналог абстрактного класса

Прямого abstract class в Go нет. Обязательное поведение выражается interface; общий код — обычной функцией, отдельным компонентом или встроенным типом.

Если общий алгоритм должен вызывать сменный шаг, зависимость передаётся явно через interface или функцию. Рассчитывать на PHP-подобный virtual вызов через embedding нельзя.

## Сравнение с PHP

| Идея | Go | PHP |
|---|---|---|
| Объектная модель | Именованные типы и методы | Классы и объекты |
| Инкапсуляция | Exported/unexported, граница package | Public/protected/private, границы классов |
| Полиморфизм | Неявно реализованные interfaces | Interfaces и наследование с совместимым поведением |
| Переиспользование | Композиция, функции, embedding | Композиция, наследование, traits |
| Абстрактная реализация | Interface + явный общий компонент | Abstract class |

[ООП в PHP](../php/oop.md) · [Модель агрегата Go](domain.md) · [Интерфейсы](interfaces.md)
