# Интерфейсы в Go

[← Go](README.md) · [Основы](fundamentals.md) · [ООП и embedding](oop.md)

**Interface** описывает набор требуемых методов. Реализация удовлетворяет контракту неявно: отдельное implements не требуется.

## Пример

Самостоятельный `main.go`:

~~~go
package main

import "fmt"

type Greeter interface {
	Greet(name string) string
}

type PrefixGreeter struct {
	Prefix string
}

func (g PrefixGreeter) Greet(name string) string {
	return g.Prefix + ", " + name
}

func Welcome(g Greeter, name string) string {
	return g.Greet(name)
}

func main() {
	fmt.Println(Welcome(PrefixGreeter{Prefix: "Hello"}, "Backend"))
}
~~~

Из папки с файлом: `go run main.go`. Результат Hello, Backend.

Welcome зависит от нужного поведения. Другая реализация может локализовать язык приветствия без изменения этой функции.

## Method sets

Методы value receiver входят в method set значения и соответствующего указателя. Методы pointer receiver входят в method set указателя.

Поэтому тип T и *T могут по-разному удовлетворять interface. Автоматическое взятие адреса при обычном вызове метода не делает все такие присваивания interface допустимыми.

## Узкие интерфейсы

Interface обычно определяется рядом с потребителем и выражает его потребность: Reader, Sender, OrderRepository.

Большой interface внешнего SDK связывает клиента с лишними возможностями. Слишком мелкие интерфейсы без реальной границы тоже добавляют шум.

## Динамический тип и значение

Ненулевое interface value хранит динамический конкретный тип и значение. Два interface могут сравниваться только при допустимых условиях; неподдерживаемое сравнение динамических значений способно вызвать panic.

Пустой interface, записываемый any, допускает любой тип, но теряет конкретный контракт. Это не замена понятной типизации данных API.

## Typed nil

Interface с динамическим типом *MyError и nil-указателем не равен nil: информация о типе присутствует.

Если ошибки нет, функция возвращает литерал nil. Возврат nil-указателя конкретного error type через error interface может создать ложное впечатление ошибки.

## Type assertion

Assertion извлекает конкретное значение при подходящем динамическом типе. Форма value, ok безопасно проверяет соответствие.

Assertion без ok вызывает panic при несовпадении. Type switch различает несколько вариантов, но большой switch по конкретным adapters может указывать на неправильно выбранную абстракцию.

## Interface и type parameter

Interface value позволяет выбрать реализацию во время выполнения. Type parameter задаёт обобщённый код с ограничениями на этапе компиляции.

Они решают разные задачи; один не заменяет другой во всех случаях.

## Стоимость и владение

Передача interface не делает изменяемый объект безопасным для конкурентного использования. Скрытый за interface указатель всё ещё может указывать на общую map или buffer.

Граница синхронизации задаётся контрактом и реализацией, а не самим словом interface.

[Sync.Map и channels](concurrency.md) · [Паттерны](patterns.md)
