# Тестирование Go

[← Go](README.md) · [Тестирование backend](../common/architecture/testing.md)

Пакет testing входит в стандартную библиотеку. Файлы тестов заканчиваются _test.go; test functions имеют вид TestName(*testing.T).

## Table-driven test

Предполагается функция unique из [разбора дедупликации](practice.md) в том же main package. Файл `main_test.go`:

~~~go
package main

import (
	"reflect"
	"testing"
)

func TestUnique(t *testing.T) {
	tests := []struct {
		name  string
		input []int
		want  []int
	}{
		{name: "empty", input: nil, want: []int{}},
		{name: "duplicates", input: []int{3, 1, 3, 2, 1}, want: []int{3, 1, 2}},
		{name: "negative", input: []int{-1, -1, 0}, want: []int{-1, 0}},
	}
	for _, test := range tests {
		t.Run(test.name, func(t *testing.T) {
			got := unique(test.input)
			if !reflect.DeepEqual(got, test.want) {
				t.Fatalf("got %v, want %v", got, test.want)
			}
		})
	}
}
~~~

В отдельном учебном module с main.go и main_test.go из его корня: `go test -v ./...`. Ожидается PASS.

## HTTP handler

Httptest.NewRecorder проверяет handler без реального socket. Httptest.NewServer создаёт локальный сервер для проверки client/server взаимодействия.

Полная integration-проверка proxy, TLS и сетевых отказов требует дополнительного окружения. Один recorder не воспроизводит все эти условия.

## Race detector

`go test -race ./...` проверяет runtime races на выполненных путях. Он не доказывает отсутствие logical lost update, deadlock и гонок в неисполненных ветках.

Shared fixture и t.Parallel требуют отдельного понимания владельца данных.

## Fuzzing

Fuzz test проверяет свойства на генерируемом вводе. Полезные свойства: parse/serialize сохраняют допустимые значения, функция не panic на произвольном вводе, нормализация идемпотентна.

Набор примеров дополняется свойством, а не копированием реализации в test.

## Benchmarks

Benchmark измеряет выбранный участок с учётом allocations. Результат зависит от окружения, compiler, входных данных и настройки.

Benchmark map lookup не является замером всей API с БД и сетью.

## Test doubles

Fake хранит простое поведение, stub возвращает подготовленный ответ, mock проверяет ожидания взаимодействия.

Double выбирается по риску. Проверка только количества вызовов может закрепить внутреннюю реализацию вместо правильного результата.

## Детерминизм

Тест использует управляемые clocks, inputs и синхронизацию. Произвольный sleep вместо ожидания конкретного события делает его медленным и нестабильным.

Timeout в тесте служит пределом зависания, но не должен быть единственной проверкой того, что конкурентная операция завершилась правильно.
