# Firecrawl: справочник

Доки: https://docs.firecrawl.dev · список страниц: https://docs.firecrawl.dev/llms.txt
API `https://api.firecrawl.dev/v2/...`, ключ в `Authorization: Bearer $FIRECRAWL_API_KEY`.

## Подключение

| Способ | Как |
|---|---|
| CLI + skills | `npx -y firecrawl-cli@latest init --all --browser` (CLI, skills для агентов, вход через браузер) |
| MCP | `https://mcp.firecrawl.dev/v2/mcp-oauth` (вход через браузер); без аккаунта доступны search, scrape, parse |
| ChatGPT / Claude | нативный коннектор Firecrawl в каталоге |

Без ключа CLI, SDK и REST разрешают search, scrape, interact и parse с лимитами. Hosted MCP без ключа: только search, scrape, parse.

## Поиск

```bash
firecrawl search "запрос" --limit 5                                # выдача с Highlights
firecrawl search "запрос" --scrape --scrape-formats markdown      # сразу с текстом страниц
firecrawl search "Apify" --sources news --tbs qdr:d               # новости за сутки
firecrawl search "закат imagesize:1920x1080" --sources images     # картинки нужного размера
firecrawl search "стоматология Батуми" --location "Batumi,Adjara,Georgia" --country GE
firecrawl search "исследование рынка e-commerce" --categories pdf
```

- Highlights (куски страницы под запрос) включены по умолчанию, выключаются `"highlights": false`.
- `sources`: `web`, `news`, `images`, `alexandria`; `limit` считается на каждый источник.
- `categories`: `research` (сайты научных изданий), `pdf`, `developer`, `gov`. Категория `github` удалена, вместо неё `developer`. `gov` и `developer` не смешиваются с другими.
- `includeDomains` / `excludeDomains` (в API) превращаются в `site:` / `-site:`.
- `tbs`: фильтр по времени, например `qdr:d` (сутки), для web и news.

Доки: https://docs.firecrawl.dev/features/search · https://docs.firecrawl.dev/features/search-highlights

## Специндексы

```bash
firecrawl developer "how do I configure retries" --limit 10        # GitHub issues, PR, README, документация
firecrawl research search-papers "тема" --limit 20                  # статьи PubMed, bioRxiv, medRxiv, arXiv
firecrawl research inspect-paper arxiv:1706.03762                   # одна статья по id
firecrawl gov "вопрос, юрисдикция, дата" --jurisdiction us-ca --limit 10   # законы и суды США
```

Доки: https://docs.firecrawl.dev/features/developer · https://docs.firecrawl.dev/features/research · https://docs.firecrawl.dev/features/gov

## Alexandria

Каталог готовых инструментов с данными (парсеры сайтов, API провайдеров, индексы).

```bash
firecrawl search "podcast conversations about AI agents" --sources web,alexandria --domain-tools --limit 2
firecrawl find-tools --options '{"providers":["particle"],"level":"tools","expand":["options","response"]}' --include-costs
firecrawl scrape particle/podcasts/episodes/search --options '{"keyword_search":"AI agents","limit":2}'
```

Найденный инструмент ещё не данные: сначала посмотри контракт (`firecrawl list <provider> <capability> --pretty`), потом запускай.

Доки: https://docs.firecrawl.dev/features/alexandria

## Разбор сайтов (нужен ключ, платно)

| Задача | Функция | Доки |
|---|---|---|
| Одна страница в markdown, JSON, скриншот | scrape | https://docs.firecrawl.dev/features/scrape |
| Все URL сайта | map | https://docs.firecrawl.dev/features/map |
| Обход всего сайта | crawl | https://docs.firecrawl.dev/features/crawl |
| Данные по схеме (таблица товаров, цен) | JSON mode | https://docs.firecrawl.dev/features/llm-extract |
| Клики, прокрутка, ввод на странице | interact | https://docs.firecrawl.dev/features/interact |
| Автономный сбор по задаче | agent | https://docs.firecrawl.dev/features/agent |
| Разобрать PDF / DOCX | parse (работает без ключа) | https://docs.firecrawl.dev/features/parse |

Перед crawl и agent назови оценку цены и дождись «да». Сначала map, чтобы понять размер сайта.

## Изменения на страницах

- `changeTracking` в `formats` при scrape: статус `new`, `same`, `changed`, `removed`; режимы `git-diff` (построчно) и `json` (по полям). Сравнивает с прошлым скрейпом, прошлое до первого скрейпа не восстанавливает.
- Monitoring: регулярная проверка страницы или сайта с уведомлением.

Доки: https://docs.firecrawl.dev/features/change-tracking · https://docs.firecrawl.dev/features/monitoring
