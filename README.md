# web-data-router

Навык (skill) для ИИ-агента: сам выбирает, чем искать и собирать данные из интернета.

- **Keenable**: поиск, чтение страниц, история сайта по датам, таблицы с десятков сайтов (SELECT)
- **Firecrawl**: разбор сайтов, карта сайта, выдача по городу, PDF и научные статьи
- **Apify**: Instagram, TikTok, Reddit, LinkedIn, отзывы Google Maps, маркетплейсы

Пишете запрос обычными словами, агент выбирает сервис и функцию. Платное запускает только после вашего «да».

## Установка

1. Скачайте [web-data-router.zip](web-data-router.zip) или папку `web-data-router`.
2. Положите папку `web-data-router` в навыки своего агента: Claude Code `~/.claude/skills/`, Claude (сайт и приложение) через загрузку навыка, другие агенты в их папку навыков.
3. Подключите сервисы как MCP-серверы (вход через браузер):
   - Keenable: `https://api.keenable.ai/mcp`
   - Keenable SELECT: `https://select.keenable.ai/mcp`
   - Firecrawl: `https://mcp.firecrawl.dev/v2/mcp-oauth`
   - Apify: `https://mcp.apify.com`
4. Спросите агента «что умеешь»: он покажет, какие сервисы подключены.

Ролик с разбором: https://youtu.be/VOyTbX8hpew · Telegram: https://t.me/maximskorohod
