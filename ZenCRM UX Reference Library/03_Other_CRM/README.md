# Другие CRM: официальные руководства

Дата проверки: 2026-12-14. Подборка ограничена релевантными разделами CRM и не претендует на полный обзор документации HubSpot и Zoho.

**Статус всех материалов: `documentation-only`.** Собственный или тестовый аккаунт не использовался, собственных скриншотов интерфейса нет.

## HubSpot

| Раздел | Официальное руководство | Назначение | Локальный файл | Статус |
|---|---|---|---|---|
| CRM, продажи | [Generate sales](https://knowledge.hubspot.com/get-started/generate-sales) | Сделки, лиды, коммуникации, автоматизация и отчётность | `sources/hubspot/hubspot-sales-overview.html` | `documentation-only` |
| Контакты, компании, сделки | [Create records on the index page](https://knowledge.hubspot.com/records/create-records-on-the-updated-index-page) | Создание записей CRM, свойства и связи | `sources/hubspot/hubspot-create-records.html` | `documentation-only` |
| Воронки, настройки | [Set up and manage object pipelines](https://knowledge.hubspot.com/deals/set-up-and-customize-your-deal-pipelines-and-deal-stages) | Воронки и стадии объектов, включая сделки | `sources/hubspot/hubspot-pipelines.html` | `documentation-only` |
| Задачи | [Create tasks](https://knowledge.hubspot.com/tasks/create-tasks) | Задачи, связи с записями, сроки, напоминания и повторение | `sources/hubspot/hubspot-tasks.html` | `documentation-only` |
| Аналитика | [Create custom reports](https://knowledge.hubspot.com/reports/create-custom-reports) | Отчёты по объектам CRM, воронкам и источникам данных | `sources/hubspot/hubspot-reports.html` | `documentation-only` |
| Настройки, поля | [Create and edit properties](https://knowledge.hubspot.com/properties/create-and-edit-properties) | Пользовательские свойства записей и правила полей | `sources/hubspot/hubspot-properties.html` | `documentation-only` |

## Zoho CRM

| Раздел | Официальное руководство | Назначение | Локальные файлы | Статус |
|---|---|---|---|---|
| Контакты | [Working with Contacts](https://help.zoho.com/portal/en/kb/crm/sales-force-automation/contacts/articles/contacts-overview) | Список контактов, представления и массовые действия | `sources/zoho-crm/zoho-contacts.html`, `.md` | `documentation-only` |
| Компании | [Managing Accounts](https://help.zoho.com/portal/en/kb/crm/sales-force-automation/accounts/articles/manage-accounts) | Организации (Accounts), их данные и связи с контактами | `sources/zoho-crm/zoho-accounts.html`, `.md` | `documentation-only` |
| Сделки, воронки | [Working with Deals](https://help.zoho.com/portal/en/kb/crm/sales-force-automation/deal-management/articles/deals-overview) | Цикл продаж, стадии, вероятность и представления сделок | `sources/zoho-crm/zoho-deals.html`, `.md` | `documentation-only` |
| Задачи | [Working with Tasks](https://help.zoho.com/portal/en/kb/crm/sales-force-automation/activities/articles/working-with-tasks-and-meetings) | Создание задач, сроки, напоминания и повторяемость | `sources/zoho-crm/zoho-tasks.html`, `.md` | `documentation-only` |
| Аналитика | [Working with Reports](https://help.zoho.com/portal/en/kb/crm/analytics-and-dashboards/reports/create-edit-reports/articles/working-with-reports) | Отчёты по контактам, сделкам, задачам и продажам | `sources/zoho-crm/zoho-reports.html`, `.md` | `documentation-only` |
| Настройки, модули | [Customizing Organization Modules](https://help.zoho.com/portal/en/kb/crm/customize-crm-account/customizing-modules/articles/customize-modules) | Модули, поля, макеты и права доступа | `sources/zoho-crm/zoho-custom-modules.html`, `.md` | `documentation-only` |

Для каждой статьи Zoho в `index.json` дополнительно указан точный `markdown_source`: официальный адрес той же статьи с суффиксом `.md`. Эти Markdown-файлы содержат фактический текст руководства; HTML является публичной клиентской страницей Help Center.

## Итог и ошибки

- Сохранены **12 из 12 документов**: 6 HubSpot и 6 Zoho CRM.
- Всего локальных файлов: **18** — 12 HTML и 6 официальных Markdown-представлений Zoho.
- Все 12 итоговых HTML и все 6 Markdown-адресов вернули **HTTP 200**. Итоговых ошибок загрузки нет.
- Первоначально проверенный адрес `https://knowledge.hubspot.com/records/create-records` вернул **HTTP 404**. Официальная ссылка `https://knowledge.hubspot.com/deals/create-deals` ведёт на актуальный `https://knowledge.hubspot.com/records/create-records-on-the-updated-index-page`; в таблице и индексе использован точный конечный URL, а исходная ошибка сохранена в `previous_errors`.
- При поиске старые короткие разделы `https://www.zoho.com/crm/help/contacts/`, `/accounts/`, `/deals/`, `/reports/` и `/customization/` возвращали **HTTP 403** и не включены в подборку. Вместо них сохранены актуальные публичные статьи на `help.zoho.com`.

`index.json` содержит точные исходные и конечные URL, назначение разделов, статусы, локальные пути, HTTP-статусы, размеры и SHA-256.
