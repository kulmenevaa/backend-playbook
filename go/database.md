# База данных и connection pool в Go

[← Go](README.md) · [SQL](../common/data/sql.md)

**database/sql** — стандартный интерфейс к SQL-БД. Конкретный driver регистрирует поддержку [СУБД](../common/GLOSSARY.md#term-dbms). Объект sql.DB управляет пулом, а не одной постоянной SQL-сессией.

## Open и Ping

Sql.Open создаёт handle по driver/DSN и не обязательно сразу устанавливает соединение. PingContext проверяет обращение в заданном context.

Приложение обычно переиспользует один настроенный DB на нужную конфигурацию, а не вызывает Open на каждый [HTTP](../common/GLOSSARY.md#term-http)-запрос.

## Pool

MaxOpenConns ограничивает открытые соединения; MaxIdleConns — простаивающие. ConnMaxLifetime/IdleTime задают [lifecycle](../common/GLOSSARY.md#term-lifecycle).

Умножение [pool](../common/GLOSSARY.md#term-pool) на [replicas](../common/GLOSSARY.md#term-replica)/workers определяет возможную нагрузку БД. Слишком маленький pool создаёт ожидание; слишком большой увеличивает [contention](../common/GLOSSARY.md#term-contention) и расходы.

DB.Stats показывает, в частности, использование и ожидание. [database/sql](https://pkg.go.dev/database/sql).

## Чтение списка

Фрагмент пакета приложения с PostgreSQL driver, зарегистрированным снаружи:

~~~go
package orderread

import (
	"context"
	"database/sql"
	"fmt"
)

type Order struct {
	ID         int64
	Status     string
	TotalCents int64
}

func List(ctx context.Context, db *sql.DB, ownerID int64) ([]Order, error) {
	if ownerID <= 0 {
		return nil, fmt.Errorf("ownerID must be positive")
	}
	rows, err := db.QueryContext(ctx, `
		SELECT id, status, total_cents
		FROM orders
		WHERE user_id = $1
		ORDER BY id DESC
		LIMIT 20
	`, ownerID)
	if err != nil {
		return nil, fmt.Errorf("query orders: %w", err)
	}
	defer rows.Close()

	result := make([]Order, 0, 20)
	for rows.Next() {
		var order Order
		if err := rows.Scan(&order.ID, &order.Status, &order.TotalCents); err != nil {
			return nil, fmt.Errorf("scan order: %w", err)
		}
		result = append(result, order)
	}
	if err := rows.Err(); err != nil {
		return nil, fmt.Errorf("iterate orders: %w", err)
	}
	return result, nil
}
~~~

Используется [таблица orders](../common/data/sql.md). OwnerID приходит из проверенного [principal](../common/GLOSSARY.md#term-principal).

Rows.Close освобождает ресурс. Rows.Err проверяет ошибку, возникшую после успешного старта запроса во время итерации.

## Nullable значения

Scan в обычную строку/число для SQL NULL может завершиться ошибкой. Sql.NullString, nullable pointer или собственный Scanner задают различение.

COALESCE допустим, если замена NULL действительно соответствует бизнес-смыслу, а не скрывает отсутствие данных.

## QueryRow

QueryRowContext возвращает один результат, а ошибка обычно обнаруживается на Scan. Sql.ErrNoRows отличается от недоступности БД.

Не нужно превращать любую ошибку запроса в not found.

## Транзакция

BeginTx закрепляет последовательность операций за транзакционной сессией. Все связанные запросы выполняются через tx, а не частично через db.

Defer [Rollback](../common/GLOSSARY.md#term-rollback) обеспечивает завершение на ошибочном пути. [Commit](../common/GLOSSARY.md#term-commit) может вернуть ошибку с неопределённым исходом при сетевом сбое; повтор должен иметь соответствующий [idempotency](../common/GLOSSARY.md#term-idempotency)-протокол.

[Полный пример inbox](idempotency.md).

## SQL parameters

Параметры передают значения без конкатенации. Нумерация placeholders зависит от driver: PostgreSQL использует $1, MySQL часто ?.

Имена столбцов и направление сортировки выбираются allowlist. Они не становятся безопасными от передачи в value placeholder.

## Context

Context ограничивает ожидание получения соединения и операции в пределах возможностей driver. Он не гарантирует универсальную отмену уже зафиксированного эффекта.

Функция не сохраняет request context в глобальном объекте и не выполняет независимую durable [job](../common/GLOSSARY.md#term-job) после завершения request.

## Тестирование

Модульные тесты могут проверять [преобразование данных](../common/GLOSSARY.md#term-data-mapping) и бизнес-правила. Интеграционный тест на реальной СУБД проверяет SQL, [ограничения целостности](../common/GLOSSARY.md#term-constraint), изоляцию и [блокировки](../common/GLOSSARY.md#term-lock).

SQLite или mock driver не доказывают поведение PostgreSQL при конкуренции.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](highload.md)**<br>Ограничение конкурентности HTTP на Go | [Go](README.md) | **[Далее →](idempotency.md)**<br>Идемпотентный consumer и Inbox на Go |

<!-- section-nav:end -->
