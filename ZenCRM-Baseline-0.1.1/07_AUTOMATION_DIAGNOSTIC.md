# Диагностика BR-18 — сохранение правила автоматизации

## Вывод

**Категория: б) запрос отклонён.** Ожидаемое сохранение не произошло. Это не вариант «сохранено, но интерфейс не обновился»: записи нет ни в API, ни в тестовой БД. Запрос присутствует и завершается валидацией HTTP 400.

## Исходное состояние и защита от дублей

- Проверяется `baseline-v3.0.0`, коммит `5da7003e680e4748c451ba3528ea9c0818b21301`; `apps/api` и `apps/web` совпадают с тегом.
- Используются только `127.0.0.1:14041`, `127.0.0.1:13041`, PostgreSQL `127.0.0.1:15441/zencrm_test` и синтетическое имя `Baseline dry-run`.
- Перед контрольным API-запросом `GET /api/automation-rules?q=Baseline%20dry-run` вернул HTTP 200 и `{ items: [], total: 0, page: 1, pageSize: 50 }`.
- Прямой read через Prisma также показал `automationRule.count = 0`.
- Сначала контрольный эквивалент payload отправлен напрямую после двух проверок отсутствия записи. Затем выполнено одно контролируемое UI-воспроизведение с тем же payload для скриншота видимой ошибки. Слепых повторов не было, обе попытки отклонены валидацией и не создали записи.

## Воспроизведённое состояние формы

Сохранённая вкладка содержала заполненную форму:

- Название: `Baseline dry-run`.
- Тип сущности: `deal`.
- Событие: `created`.
- Условия: `{}`.
- Действие: `update_fields` с `params: {}`.
- Приоритет 100, maxDepth 5, maxPerHour 100.
- Кнопка «Сохранить» доступна: client-side `valid` и `conditionsValid` не блокируют её (`apps/web/src/components/automation.tsx:205`, `:222`). Ошибки «Невалидный JSON» нет.
- После исходной операции Modal остаётся открытым, а `ErrorBox` показывает `actions.0.property type should not exist; actions.0.property params should not exist`.

Скриншот: `screenshots/other/automation-validation.png`.

## Метод, путь, статус и обезличенный ответ

Контрольный запрос с тем же payload, который формирует `RuleForm` (`automation.tsx:177-196`), через локальную тестовую учётную запись:

| Параметр | Фактический результат |
|---|---|
| Метод | `POST` |
| Путь | `/api/automation-rules` |
| HTTP-статус | `400 Bad Request` |
| Ответ | `{ "message": ["actions.0.property type should not exist", "actions.0.property params should not exist"], "error": "Bad Request", "statusCode": 400 }` |

Перед этим диагностический запуск с другой тестовой учётной записью остановился на обязательной смене временного пароля с HTTP 403 и не дошёл до валидации automation DTO. Этот промежуточный ответ не использован как объяснение BR-18.

## Проверка результата

- Сразу после контрольного POST повторный `GET /api/automation-rules?q=Baseline%20dry-run` вернул HTTP 200 и `total: 0`.
- После обновления вкладки `/automations/rules` интерфейс показывает `Правила 0` и `Правила не найдены`.
- Скриншот после reload: `screenshots/other/automation-after-reload.png`.
- Активация, dry-run, run и внешние действия не вызывались.

## Консоль и серверные ошибки

Используемый built-in browser tool не предоставляет чтение консоли браузера или network log. Поэтому отсутствие console errors не утверждается. Фактический ответ получен контрольным API-запросом, а исходный UI error подтверждает, что mutation получила ошибку и отобразила её через `ErrorBox`.

В доступном серверном логе изолированного API записей `ERROR`, `actions.0`, `Baseline dry-run` или `Bad Request` нет. Ожидаемый ответ ValidationPipe 400 не породил отдельной серверной ERROR-записи. Это не означает отсутствие запроса: HTTP 400 подтверждён прямым воспроизведением.

## Причина по исходному коду

- Web отправляет каждый action как `{ type, params }` (`apps/web/src/components/automation.tsx:184`) через `POST /automation-rules` (`apps/web/src/lib/automation-api.ts:321`).
- API принимает `CreateRuleDto.actions` как `Record<string, unknown>[]` с `@ValidateNested({ each: true })`, но без вложенного класса и `@Type` (`apps/api/src/automation/automation.dto.ts:16`). Аналогичное поле есть в `UpdateRuleDto` (`:29`).
- Глобальный ValidationPipe настроен с `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true` (`apps/api/src/setup.ts:29`). Вложенный plain object не получает допустимых decorated properties, поэтому `type` и `params` отклоняются.
- `AutomationService.createRule` не вызывается успешно до записи, поскольку глобальная валидация отклоняет запрос раньше. Это согласуется с нулевым количеством записей.

## Отдельное будущее исправление

Вне этого задания потребуется ввести вложенный `RuleActionDto` с разрешёнными `type` и `params`, подключить его через `@Type(() => RuleActionDto)` для create/update, сохранить расширяемое содержимое `params` и добавить API/e2e проверки создания и обновления правила. Также нужен браузерный сценарий: заполнение → POST 201 → закрытие Modal → запись после invalidate/refetch → сохранение после reload. Код в 0.1.1 не изменялся.
