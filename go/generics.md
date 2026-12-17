# Generics в Go

[← Go](README.md) · [Интерфейсы](interfaces.md)

**Generics** позволяют написать функцию или тип с параметром типа. Compiler проверяет, что конкретный тип удовлетворяет constraint и что тело использует допустимые операции.

Основной смысл — переиспользовать алгоритм с сохранением статической типизации.

## Type parameter

Самостоятельный `main.go`:

~~~go
package main

import "fmt"

func Contains[T comparable](values []T, target T) bool {
	for _, value := range values {
		if value == target {
			return true
		}
	}
	return false
}

func main() {
	fmt.Println(Contains([]int{1, 2, 3}, 2))
	fmt.Println(Contains([]string{"go", "php"}, "rust"))
}
~~~

Из папки с файлом: `go run main.go`. Ожидается true и false.

Compiler может вывести T по аргументам. Явное `Contains[int](...)` тоже допустимо.

## Constraint

Constraint определяет допустимое множество типов и операции над значениями type parameter.

Any допускает произвольный тип, но не разрешает операции, не существующие у всех допустимых типов. Comparable нужен для соответствующих операций сравнения и ключей map.

Ограничение сравнимости не означает, что сравнение любых interface values всегда безопасно: динамическое несравнимое значение interface может привести к panic.

## Union и underlying type

Самостоятельный `main.go` в отдельной папке:

~~~go
package main

import "fmt"

type Number interface {
	~int | ~int64 | ~float64
}

func Sum[T Number](values []T) T {
	var total T
	for _, value := range values {
		total += value
	}
	return total
}

type Score int64

func main() {
	fmt.Println(Sum([]Score{10, 20, 30}))
}
~~~

Ожидается 60. Знак ~ включает типы с соответствующим underlying type. Без ~int64 именованный Score не входил бы в этот конкретный член множества.

Union здесь задаёт constraint, а не обычное runtime-перечисление вариантов значения.

Пример не задаёт точную денежную арифметику и не проверяет переполнение. Constraint с float64 не делает округление финансово корректным.

## Generic type

Фрагмент package collection:

~~~go
package collection

type Stack[T any] struct {
	values []T
}

func (s *Stack[T]) Push(value T) {
	s.values = append(s.values, value)
}

func (s *Stack[T]) Pop() (T, bool) {
	var zero T
	if len(s.values) == 0 {
		return zero, false
	}
	last := len(s.values) - 1
	value := s.values[last]
	s.values[last] = zero
	s.values = s.values[:last]
	return value, true
}
~~~

Zero value Stack готов к использованию. Возвращаемый bool отличает пустой stack от сохранённого zero value.

Обнуление удалённого элемента освобождает ссылки из backing array для GC. Stack не является конкурентно безопасным сам по себе.

## Generics и interface values

Interface value позволяет подставить реализацию во время выполнения через методы.

Type parameter задаёт статически проверяемый обобщённый код. Для Sender с внешними adapters обычный interface часто понятнее generic API.

Приём interface не означает отсутствие allocations, а type parameter не обещает универсальное ускорение. Производительность измеряется для конкретного кода/compiler.

## Ограничения

Метод generic receiver использует параметры типа receiver. Объявить у обычного метода произвольные дополнительные собственные type parameters как у generic function нельзя в используемой модели языка.

Типичный выход — отдельная generic function или generic type, если это улучшает контракт.

Нельзя применять + к T any: операция должна быть допустима по constraint.

## Границы применения

Generics полезны для контейнеров, поиска, преобразований и общих алгоритмов.

Generic repository на все сущности может скрыть нужные бизнес-операции и сложный SQL. Устранение повторяющегося синтаксиса не должно уничтожать предметный смысл.

Официальные определения: [Go specification: type parameters](https://go.dev/ref/spec#Type_parameter_declarations).
