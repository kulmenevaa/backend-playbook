# Grafana, метрики и observability

[← Главная](../../README.md) · [Все темы](../../TOPICS.md)

## Grafana и источники данных

Grafana запрашивает источники данных, визуализирует и поддерживает alerting. В типичном наборе метрики собирает Prometheus, логи хранятся в Loki, [traces](../GLOSSARY.md#term-trace) — в Tempo или другом [backend](../GLOSSARY.md#term-backend). Это разные роли. [Grafana fundamentals](https://grafana.com/docs/grafana/latest/fundamentals/).

## Metrics, logs и traces

Метрики показывают агрегаты и тенденции, логи — события с контекстом, trace — путь конкретной операции через компоненты. Связь request_id/trace_id позволяет перейти от всплеска ошибок к запросу. Не все запросы обязаны иметь сохранённый trace: есть [sampling](../GLOSSARY.md#term-sampling).

## Агрегация histogram и p95

Среднее перцентилей отдельных [Pods](../GLOSSARY.md#term-pod) не является общим [p95](../GLOSSARY.md#term-percentile) запросов. Для classic [histogram](../GLOSSARY.md#term-histogram) сначала агрегируй rates bucket по le и нужной группе, потом вычисляй histogram_quantile. Результат оценочный, точность зависит от buckets. [Histograms](https://prometheus.io/docs/practices/histograms/).

## Cardinality и labels

Каждая комбинация [labels](../GLOSSARY.md#term-label) создаёт series. Неограниченные user_id/request_id/raw URL дают высокую [cardinality](../GLOSSARY.md#term-cardinality). Для метрик используй route template и ограниченный набор labels; подробный идентификатор оставляй в контролируемом контексте логов/trace.

## Alerting по влиянию на пользователя

Алерт связывается с влиянием на пользователя: ошибками, задержками и отставанием обработки. Порог учитывает [SLO](../GLOSSARY.md#term-slo), длительность и объём трафика. У алерта должны быть владелец, действие и [runbook](../GLOSSARY.md#term-runbook). Отсутствие данных рассматривается отдельно от нулевых ошибок; CPU 90% без эффекта не всегда повод будить дежурного.

## Код: PromQL для Grafana Explore

Предполагается, что приложение экспортирует counter `http_requests_total` с labels service/status и classic histogram `http_request_duration_seconds_bucket` с service/route/le. Это учебные имена, не автоматически доступные метрики Laravel.

RPS:

~~~promql
sum(rate(http_requests_total{service="orders"}[5m]))
~~~

Доля [HTTP](../GLOSSARY.md#term-http) 5xx для одного сервиса:

~~~promql
(
  sum(rate(http_requests_total{service="orders",status=~"5.."}[5m]))
  or vector(0)
)
/
sum(rate(http_requests_total{service="orders"}[5m]))
~~~

При нулевом общем трафике результат не является полезной оценкой error rate. `or vector(0)` покрывает отсутствующую series ошибок, но не делает отсутствие самого сервиса нормой.

p95 по шаблону route, секунды:

~~~promql
histogram_quantile(
  0.95,
  sum by (le, route) (
    rate(http_request_duration_seconds_bucket{service="orders"}[5m])
  )
)
~~~

## Код: alert rule Prometheus

YAML относится к **Prometheus rules**, а не к экспортируемому dashboard Grafana.

~~~yaml
groups:
  - name: orders-api
    rules:
      - alert: OrdersHighErrorRate
        expr: |
          (
            (
              sum(rate(http_requests_total{service="orders",status=~"5.."}[5m]))
              or vector(0)
            )
            /
            sum(rate(http_requests_total{service="orders"}[5m]))
          ) > 0.02
          and
          sum(rate(http_requests_total{service="orders"}[5m])) > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Orders API error rate exceeds 2%"
~~~

Порог и окно — учебные; согласуй их с SLO и трафиком. Для unavailable/no data нужен отдельный сигнал. Проверка при установленном Prometheus: `promtool check rules alerts.yml`.

## Минимальный dashboard

RPS, 5xx, p50/p95/p99, in-flight, DB [pool](../GLOSSARY.md#term-pool) wait, длительность/lock wait SQL, очередь/возраст старейшей [job](../GLOSSARY.md#term-job), [consumer](../GLOSSARY.md#term-consumer) lag, [outbox](../GLOSSARY.md#term-outbox) age и версия релиза.

## Рост хвоста задержек

Рост p95 при почти прежнем среднем означает ухудшение части запросов. Разрез по route и dependency помогает найти долгий SQL, pool wait или внешний I/O. Timestamps на этапах [WebSocket](../GLOSSARY.md#term-websocket) отличают задержку передачи события от задержки клиентского рендера.

**Типичная ошибка:** измерять только CPU и считать, что качество сервиса под контролем.

<!-- section-nav:start -->

---

| Назад | Раздел | Далее |
| :--- | :---: | ---: |
| — | [Наблюдаемость](../../TOPICS.md#наблюдаемость) | **[Далее →](sentry.md)**<br>Sentry |

<!-- section-nav:end -->
