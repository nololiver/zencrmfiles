# Окружение и воспроизводимость

## Платформа

- Windows, команды выполнялись через Git Bash.
- Node.js `v24.11.1`, исполняемый файл `C:/Program Files/nodejs/node`.
- API: NestJS 11, Prisma 6.19.3, TypeScript 5.6, Jest 29.
- Web: Next.js 15.5.29, React 19.3.1, TypeScript 5.6, ESLint 9.39.5.
- PostgreSQL 17.6 Windows x64, отдельный переносимый экземпляр.
- Браузерная регрессия: Kimi Code Desktop built-in browser, локальные HTTP-маршруты.

Системная npm-обёртка возвращала код 49. Использовался прямой запуск Node и `C:/Program Files/nodejs/node_modules/npm/bin/npm-cli.js`; зависимости и lockfile не менялись.

## Изоляция

| Ресурс | Значение |
|---|---|
| Корень | `C:/Users/nolol/OneDrive/Desktop/ZenCRM/ZenCRM` |
| Runtime | `.runtime/baseline-0.1/` |
| PostgreSQL data | `.runtime/baseline-0.1/pgdata/` |
| Uploads | `.runtime/baseline-0.1/uploads/` |
| База | `zencrm_test` |
| Пользователь БД | `zencrm_test` |
| PostgreSQL | `127.0.0.1:15441` |
| API | `http://127.0.0.1:14041/api` |
| Web | `http://127.0.0.1:13041` |

`DATABASE_URL=postgresql://zencrm_test@127.0.0.1:15441/zencrm_test?schema=public`.

Локальный экземпляр использует trust только для тестового контура. Секреты, пароль тестового администратора и токены в архив не включены. Рабочая база и существующие порты приложения не использовались для миграций и e2e.

## Основные команды

Из `apps/api`, с указанным выше тестовым `DATABASE_URL`:

```bash
node node_modules/prisma/build/index.js migrate deploy
node node_modules/typescript/bin/tsc --noEmit -p tsconfig.json
node node_modules/jest/bin/jest.js --config jest.config.js
node node_modules/jest/bin/jest.js --config jest-e2e.config.js --runInBand
node node_modules/@nestjs/cli/bin/nest.js build
```

Из `apps/web`:

```bash
API_INTERNAL_URL=http://127.0.0.1:14041 node /c/Program\ Files/nodejs/node_modules/npm/bin/npm-cli.js run build
node node_modules/typescript/bin/tsc --noEmit
node node_modules/eslint/bin/eslint.js . -f json
HOSTNAME=127.0.0.1 API_INTERNAL_URL=http://127.0.0.1:14041 node node_modules/next/dist/bin/next start -p 13041
```

`API_INTERNAL_URL` необходим при Web build: rewrite `/api` фиксируется в manifest. E2e очищает тестовую БД; его нельзя запускать после подготовки браузерных данных без повторного provisioning. Реальные внешние провайдеры не подключались.

## Диагностика 0.1.1

Повторно использованы уже запущенные изолированные API, Web и PostgreSQL. Новые действия ограничены чтением тестовой БД, GET списка правил, одним контрольным POST с заведомо отклоняемым исходным payload после проверки отсутствия дублей, reload страницы правил и чтением исходного кода. Активация и выполнение автоматизации не вызывались. Штатные unit/e2e/build/lint не перезапускались, их результаты относятся к исходному прогону 0.1.
