# Примеры: запрос → инструмент

| Запрос человека | Инструмент и вызов |
|---|---|
| Найди свежие обзоры CRM для малого бизнеса с ценами | Keenable search, свежее сверху |
| Что нового у [конкурент] за последние 12 часов? | Keenable search, `published_after: "12h"` |
| Какие новые страницы про тарифы [конкурент] появились за неделю? | Keenable search, `acquired_after: "7d"`, `site: конкурент.com` |
| Найди обсуждения "Битрикс24" на Reddit и Хабре, без Pinterest | Keenable search, `"Битрикс24" site:reddit.com OR site:habr.com`, `exclude_domains: ["pinterest.com"]` |
| Найди агентства Google Ads, только из Грузии, без каталогов | Keenable search + `objective` |
| Открой тарифы этих 3 сервисов и выпиши цены | Keenable fetch, `content.prompt` |
| Покажи главную [конкурент] в 5 точках за этот год | Keenable Time Machine: versions (`collapse: month`) → 5 дат → fetch `as_of` |
| Что было на странице тарифов в июне 2026? | Keenable Time Machine fetch, `as_of: 2026-06-30T23:59:59Z` |
| Присылай новые статьи про ИИ-агентов | Keenable Monitors, тема (нужен ключ, создание после «да») |
| Скажи, если [конкурент] поменяет цены | Keenable Monitors `type: page` или Firecrawl monitor (после «да») |
| Онлайн-школы по таргету: цена, длительность, таблицей | Keenable SELECT (если нет: search + fetch и сборка таблицы вручную) |
| Покажи карту сайта [конкурент] | Firecrawl map |
| Собери со всего сайта товары с ценами | Firecrawl map → оценка размера → crawl + JSON mode после «да» |
| Цены видны только после клика на вкладку | Firecrawl interact |
| Какие стоматологии видит человек из Батуми? | Firecrawl search, `location` + `country: GE` |
| Найди PDF-исследования рынка e-commerce | Firecrawl search, `categories: pdf` |
| Почему в n8n webhook отдаёт 404? | Firecrawl developer |
| Научные статьи о влиянии коротких видео на внимание | Firecrawl research search-papers |
| Найди подкасты про ИИ-агентов с выпусками и датами | Firecrawl Alexandria |
| Новости про Apify за сутки | Firecrawl search, `sources: news`, `tbs: qdr:d` (или Keenable `published_after: "1d"`) |
| Собери 50 последних постов [аккаунт] в Instagram | Apify: search-actors → один явный кандидат → цена → «да» → call-actor |
| Топ-20 роликов Douyin по теме за месяц | Apify; если подходящих акторов несколько, вопрос «Через что собираем?» |
| Отзывы о [конкурент] с Google Maps и главные жалобы | Apify google maps reviews → анализ жалоб |
| Сколько стоит собрать 1000 отзывов с Google Maps? | Apify fetch-actor-details → расчёт, без запуска |
| Спарси [малоизвестная площадка] | Apify search-actors ничего не нашёл → вопрос с вариантами: Firecrawl / Keenable / свой актор |
