# 01 — Application Shell AmoCRM

Фактическая навигация AmoCRM в тестовом аккаунте. Снимки сделаны при viewport 1440×900, без изменения настроек аккаунта.

| Раздел | Состояние и маршрут |
|---|---|
| Рабочий стол | `/dashboard/?sel=all&period=week&pipeline_id=11615514` |
| Сделки | `/leads/pipeline/?skip_filter=Y` |
| imBox | `/imbox/` |
| Задачи | `/todo/calendar/month/?skip_filter=Y&useFilter=y&sel=180084098` |
| AI-агенты и боты | `/agents-and-bots/` |
| Списки | `/contacts/list/companies/?skip_filter=Y` |
| Почта | `/mail/inbox/` |
| Аналитика | `/events/list/` |
| amoМаркет | `/amo-market/` |
| Настройки | `/settings/new_version/` |
| Меню аккаунта и темы | `11-account-menu.png`: профиль, номер клиента, выход, auto/light/dark и поддержка; viewport 1280×720, DPR 2 |

- `index.json` — краткий индекс PNG, URL и сценария для каждого раздела.
- `route-map.json` — фактические видимые ссылки, заголовки и текст навигации, собранные из DOM в момент снимков.

Источник: `https://magazinonce.amocrm.ru/`.
