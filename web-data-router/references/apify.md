# Apify: справочник

Доки MCP: https://github.com/apify/apify-mcp-server · магазин акторов: https://apify.com/store

## Подключение

| Клиент | Как |
|---|---|
| Любой с OAuth | сервер `https://mcp.apify.com`, вход через браузер. Настройки и выбор инструментов: конфигуратор на https://mcp.apify.com |
| Без OAuth | заголовок `Authorization: Bearer $APIFY_TOKEN`, токен из https://console.apify.com/settings/integrations |
| ChatGPT | Settings → Connectors (Developer mode) → Create: URL `https://mcp.apify.com`, Authentication: OAuth |
| Claude Code | плагин: `/plugin marketplace add apify/apify-claude-code-plugin`, затем `/plugin install apify@apify` и `/reload-plugins` |
| Локально | `npx -y @apify/actors-mcp-server` с переменной `APIFY_TOKEN` |

Токен не просить в чат. Если Apify не подключён, объяснить подключение и ничего не запускать.

## Инструменты MCP

| Инструмент | Что делает |
|---|---|
| `search-actors` | поиск акторов в Apify Store по задаче |
| `fetch-actor-details` | входные параметры, README, цена; схема выхода по запросу (`output: {"outputSchema": true}`) |
| `call-actor` | запускает актор и ждёт 30–45 секунд; возвращает статус и id хранилищ, сами данные лежат в датасете |
| `get-actor-run` | статус долгого запуска |
| `get-dataset-items` | чтение собранных данных |
| `abort-actor-run` | остановить запуск |
| `apify--web-search`, `apify--web-fetch` | веб-поиск и чтение страницы (для этого лучше Keenable) |

Отдельный актор можно подключить как инструмент, например `apify/instagram-scraper`: параметры строятся из его схемы.

## Как выбирать актор

1. Ищи по площадке и действию: «instagram posts scraper», «google maps reviews», «douyin video search».
2. Сравни кандидатов: та ли площадка, нужные ли поля, модель цены (за результат, за запуск, за время), число пользователей и рейтинг, дата последнего обновления.
3. Один явно лучше остальных → покажи человеку и запускай после «да».
4. Нет подходящего или несколько равных → вопрос «Через что собираем?» с вариантами (см. SKILL.md). Не выбирай сам.
5. Перед запуском проверь вход через `fetch-actor-details`: обязательные поля, лимит результатов. Ставь лимит, равный объёму, о котором договорились, чтобы не уйти в лишние траты.

## Частые задачи (ориентиры для поиска, конкретный актор проверять через search-actors)

| Задача | Что искать |
|---|---|
| Посты и комментарии Instagram | instagram scraper |
| Ролики и метрики TikTok | tiktok scraper |
| Тренды Douyin, Xiaohongshu | douyin / xiaohongshu scraper |
| Обсуждения Reddit | reddit scraper |
| Отзывы и карточки Google Maps | google maps scraper / reviews |
| Товары и отзывы Amazon | amazon product scraper |
| Профили и вакансии LinkedIn | linkedin scraper |

## Деньги

- Цена у каждого актора своя, её возвращает `fetch-actor-details`. Назови оценку за договорённый объём до запуска.
- Запуск только после «да» человека.
- Данные остаются в датасете запуска: читай через `get-dataset-items`, повторно не запускай.
