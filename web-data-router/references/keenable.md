# Keenable: справочник

Доки: https://docs.keenable.ai · полный список страниц: https://docs.keenable.ai/llms.txt
Base URL `https://api.keenable.ai`. С ключом: заголовок `X-API-Key: $KEENABLE_API_KEY`. Без ключа: пути `/public` и заголовок `X-Keenable-Title: <имя приложения>`.

## Подключение

| Способ | Как |
|---|---|
| MCP (поиск и чтение) | `https://api.keenable.ai/mcp`, ключ необязателен (`X-API-Key`); для клиентов со входом через браузер `https://api.keenable.ai/mcp-oauth`. Инструменты: `search_web_pages`, `fetch_page_content`, `get_billing`, с ключом ещё Monitors |
| MCP SELECT | `https://select.keenable.ai/mcp`, вход через аккаунт или `X-API-Key`. REST с ключом у SELECT нет |
| ChatGPT / Claude | коннекторы «Keenable» и «Keenable SELECT» в каталоге |
| Claude Code | `claude mcp add --transport http keenable https://api.keenable.ai/mcp` |
| Агент без MCP | `npx skills add keenableai/keenable-mcp --skill keenable-web-search -a claude-code -y` (только поиск, без ключа) |

Если в клиенте есть свой веб-поиск (WebSearch, встроенный поиск Codex), агент будет путаться между ними. Чтобы Keenable был основным, встроенный лучше выключить: https://docs.keenable.ai/default-web-tool

## Поиск `POST /v1/search`

```json
{"query": "обзор CRM для малого бизнеса с ценами", "max_results": 10}
```

| Параметр | Что делает |
|---|---|
| `query` | фраза-описание нужной страницы; операторы: `"точная фраза"`, `site:a.com OR site:b.com`, `-site:a.com`, `-"фраза"` (`OR` заглавными) |
| `mode` | `pro` (по умолчанию, глубже) или `realtime` (быстрее) |
| `published_after` / `published_before` | дата, ISO или `30min`, `12h`, `7d`, `2w`, `6mo`, `1y`; отбрасывает страницы без даты |
| `acquired_after` / `acquired_before` | когда страница попала в индекс |
| `query_time` | выдача, какой она была в индексе на момент (позже проиндексированное исключается) |
| `site` | один сайт с поддоменами, можно с путём |
| `exclude_domains` | до 1000 хостов; `.gov` убирает всю зону |
| `objective` | 1–3 предложения контекста: для кого, где, что не подходит. Улучшает ранжирование, цена та же |
| `max_results` | 1–50 |
| `snippet_max_length` | 180–10000 знаков |
| `disable_cards` | убрать карточки Keenable (курсы, факты о компаниях) |
| `moderation` | `moderate` / `strict` |

Доки: https://docs.keenable.ai/api-reference/search

## Чтение страниц `POST /v1/fetch`

```json
{"urls": ["https://site-a.com/prices", "https://site-b.com/pricing"],
 "content": {"prompt": "Выпиши тарифы и цену в месяц, по строке на тариф"},
 "retrieval": {"max_age_hours": 0}}
```

- До 20 URL за вызов.
- `content`: `prompt` (ответ на вопрос по странице), `schema` (JSON по схеме в поле `structured`), `links: 50`, `images: 10`, `max_chars: 20000`.
- `retrieval.max_age_hours`: `0` читает вживую, `24` берёт копию младше суток, `-1` только сохранённая копия.

Доки: https://docs.keenable.ai/api-reference/fetch-post

## Time Machine (ранний доступ)

Включается для организации через support@keenable.ai. Без этого `403 Feature not enabled`.

| Эндпоинт | Тело | Что даёт |
|---|---|---|
| `POST /v1/time-machine/versions` | `{"url": "...", "from": "2026-01-01T00:00:00Z", "to": "2026-12-01T00:00:00Z", "collapse": "month", "limit": 100}` | даты сохранённых копий (`acquired_at`), бесплатно в раннем доступе; `has_more` + `cursor` для следующей страницы |
| `POST /v1/time-machine/fetch` | `{"urls": ["..."], "as_of": "<acquired_at>", "content": {"max_chars": 50000}}` | страница такой, какой была на дату; до 10 URL |
| `POST /v1/time-machine/search` | `{"query": "...", "as_of": "2026-06-01T00:00:00Z", "max_results": 5}` | поиск по интернету на дату |

`collapse`: `hour`, `day`, `week`, `month`, `year`, `none`.

Доки: https://docs.keenable.ai/api-reference/time-machine

## SELECT

Агент пишет один read-only SQL (DuckDB) и вызывает MCP-инструмент `select`.

| Функция | Что делает |
|---|---|
| `WEB_SEARCH('q1', 'q2', ..., published_after := '1y')` | несколько поисков, одна строка на уникальный URL: `url, title, content, snippet, published_at, query` |
| `WEB_FETCH('https://...')` | читает указанные страницы |
| `SEM_EXTRACT(content, 'поле')` | одно значение на строку; `evidence := true` добавляет цитаты |
| `SEM_EXTRACT_ALL(content, 'что одно значение', поле := '...')` | все совпадения списком, раскрывать через `UNNEST(..., recursive := true)` |
| `SEM_MATCH(col, 'условие')` | фильтр в WHERE |
| `SEM_SCORE(col, 'запрос')` | сортировка по релевантности |
| `SEM_NORM(col, 'подсказка')` | склейка одинаковых значений, для GROUP BY |

Правила: колонку `content` целиком вернуть нельзя (извлекай или `substr(content, 1, 10000)`). Каждый результат получает id; следующий вопрос к той же таблице: `FROM <id>` без новых поисков. Опубликовать ссылкой: `generate_html_report`, снять: `revoke_html_report`. Запрос идёт от секунд до минут. В Deep Research ChatGPT не работает.

Пример:

```sql
SELECT SEM_NORM(school, 'одна школа под разными названиями') AS school,
       COUNT(DISTINCT url) AS sources, MODE(price_rub) AS price_rub, MODE(weeks) AS weeks
FROM (
  SELECT url, UNNEST(SEM_EXTRACT_ALL(content, 'онлайн-курс по таргетированной рекламе',
      school := 'название школы', price_rub := 'цена в рублях, только число',
      weeks := 'длительность в неделях, только число'), recursive := true)
  FROM WEB_SEARCH('курсы таргетированной рекламы цена длительность',
                  'обучение таргетологов онлайн школа', published_after := '1y')
)
GROUP BY SEM_NORM(school, 'одна школа под разными названиями')
ORDER BY sources DESC LIMIT 20
```

Гайд, который читает агент: https://select.keenable.ai/guide.md · доки: https://docs.keenable.ai/select

## Monitors (нужен ключ)

Следят за новыми страницами по теме или за изменениями одной страницы (`"type": "page"`) и шлют вебхук.
- Перед созданием проверь существующие: `GET /v1/monitors`. Повторно используй подходящий активный.
- Создание с заголовком `Idempotency-Key`. Тема пишется обычными словами.
- Результаты: `GET /v1/monitors/{id}/results`; история страницы: `GET /v1/monitors/{id}/versions`.
- Пауза: `PATCH {"status": "paused"}` вместо удаления.

Доки: https://docs.keenable.ai/products/monitors

## Лимиты и ошибки

- Бесплатно 100 000 запросов в месяц, дальше $4 за 1000. Без ключа 1000 в час и 10 в секунду на IP.
- `402` кончились кредиты: стоп, сказать человеку. `429`: ждать `Retry-After`. `5xx`: проверить https://status.keenable.ai
- Без аккаунта: оплата за запрос через x402 (USDC на Base), SELECT $0.10 за запрос: https://docs.keenable.ai/pay-per-request
