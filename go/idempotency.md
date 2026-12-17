# Идемпотентный consumer и Inbox на Go

[← Go](README.md) · [Гарантии доставки](../common/messaging/delivery-guarantees.md)

Фрагмент приложения использует database/sql и PostgreSQL. SQL driver регистрируется вызывающим приложением.

Нужны accounts(id, balance_cents) из [транзакций](../common/data/transactions.md) и processed_events из [дедупликации](../common/messaging/deduplication-ordering.md).

## Marker и бизнес-эффект в одной транзакции

~~~go
package billing

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
)

type CreditEvent struct {
	ID          string
	AccountID   int64
	AmountCents int64
}

func ApplyCredit(ctx context.Context, db *sql.DB, event CreditEvent) error {
	if event.ID == "" || event.AccountID <= 0 || event.AmountCents <= 0 {
		return fmt.Errorf("invalid credit event")
	}
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("begin credit: %w", err)
	}
	defer tx.Rollback()

	var claimedID string
	err = tx.QueryRowContext(ctx, `
		INSERT INTO processed_events (consumer_name, event_id)
		VALUES ($1, $2)
		ON CONFLICT DO NOTHING
		RETURNING event_id
	`, "credit-v1", event.ID).Scan(&claimedID)
	if errors.Is(err, sql.ErrNoRows) {
		return nil
	}
	if err != nil {
		return fmt.Errorf("claim event: %w", err)
	}

	result, err := tx.ExecContext(ctx, `
		UPDATE accounts
		SET balance_cents = balance_cents + $1
		WHERE id = $2
	`, event.AmountCents, event.AccountID)
	if err != nil {
		return fmt.Errorf("credit account: %w", err)
	}
	affected, err := result.RowsAffected()
	if err != nil {
		return fmt.Errorf("read affected rows: %w", err)
	}
	if affected != 1 {
		return fmt.Errorf("account not found")
	}
	if err := tx.Commit(); err != nil {
		return fmt.Errorf("commit credit: %w", err)
	}
	return nil
}
~~~

ON CONFLICT без возвращённой строки означает уже обработанный ID для этого [consumer](../common/GLOSSARY.md#term-consumer). Отложенный [Rollback](../common/GLOSSARY.md#term-rollback) закрывает не изменившую данные [транзакцию](../common/GLOSSARY.md#term-transaction).

Для нового события ошибка UPDATE, отсутствие счёта или переполнение bigint откатывают и marker.

## Связь с брокером

При nil [adapter](../common/GLOSSARY.md#term-adapter) подтверждает [delivery](../common/GLOSSARY.md#term-delivery); при ошибке выбирает [retry](../common/GLOSSARY.md#term-retry)/DLQ. [Commit](../common/GLOSSARY.md#term-commit) мог состояться при потерянном ответе: повтор встретит marker и не начислит деньги снова.

Источник должен быть аутентифицирован, schema и [UUID](../common/GLOSSARY.md#term-uuid) проверяются validation-контрактом. Одинаковый ID с другим [payload](../common/GLOSSARY.md#term-payload) требует обнаружения нарушения.

Пример защищает эффект БД. Он не включает внешний платёж в SQL-транзакцию.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| **[← Назад](database.md)**<br>База данных и connection pool в Go | [Go](README.md) | **[Далее →](http.md)**<br>HTTP-клиент на Go |

<!-- section-nav:end -->
