# Magnitola

Музыкальный форк Torsher (AGPL-3.0, атрибуция обязательна): один контейнер — сервер, панель и ТВ-витрина; каталог Deezer, тексты LRCLIB, своя библиотека и торренты. Статус: строится MVP по `intent/plan.md` (утверждён, мерж PR #3). Дизайн и обоснования — `intent/spec.md`, журнал решений — `intent/intent.md`.

**Единица работы — задача `T<веха>.<n>` из плана.** Перед задачей прочитай её текст в `intent/plan.md` и §0 «Как пользоваться планом» (правила 1–7). Отклонение от плана правится в `plan.md` тем же коммитом.

## Команды

```bash
pnpm install --frozen-lockfile                  # pnpm 12.14, Node >= 24
pnpm lint && pnpm typecheck && pnpm test && pnpm build   # зелёный порог (правило 2); CI гоняет lint/typecheck/test + site и tv-shell-webos
pnpm generate:api                               # OpenAPI сервера -> packages/api-client/src/generated/index.ts (закоммичен)
pnpm i18n:check                                 # парность трёх локалей + псевдо-локаль — ворота для любой задачи с текстами
pnpm --filter @torsher/release-parser accuracy  # точность парсера по корпусу (>= 90 % по каждому полю)
pnpm dev:stand                                  # дев-стенд: сервер + панель + витрина
pnpm --filter @torsher/tv build:demo            # демо-сборка витрины (vite --mode demo), работает без сервера
pnpm --filter @torsher/web build:demo           # демо-сборка панели (NUXT_PUBLIC_DEMO=1)
```

Сервер-задачи: `pnpm --filter @torsher/server typecheck && pnpm --filter @torsher/server test`; миграции — `pnpm --filter @torsher/server db:generate` (drizzle-kit). Тесты одного пакета — всегда `pnpm --filter <пакет> test`.

## Архитектура

- `apps/server` — Fastify + zod (`fastify-type-provider-zod`, `@fastify/swagger`), Drizzle over SQLite (`better-sqlite3`), ESM; отдельного `build` нет — Node 24 запускает TS напрямую. Маршруты регистрирует `src/routes/api.ts` по префиксам (`/catalog`, `/titles`, …); OpenAPI — `scripts/openapi.ts`. Внедрения зависимостей нет: синглтон-модули, `getDb()`, `config` с lazy-геттерами.
- Каталог — внешний провайдер за контрактом `CatalogProvider` (спека §4.1). Сейчас это TMDB (`services/tmdb/`); по плану его заменяет Deezer (`services/catalog/`, T3.2–T3.8). В БД хранятся только строковые ключи `<провайдер>:<kind>:<id>` в колонках и блобы ответов в `meta_cache`; таблиц каталога нет.
- `engine/` — Go-движок торрентов (бинарник `torsher-engine`), формат-agnostic, о домене не знает; сервер общается с ним через `services/engine`.
- `apps/web` — панель (Nuxt/Vue); `apps/tv` — ТВ-витрина (Vue 3 + Vite + hls.js, пультовая навигация — `focus/`); `apps/site` — VitePress (EN), его `build` собирает и обе демо-сборки. `apps/tv-shell-{webos,android}` — оболочки ТВ, в MVP не выпускаются (переменная `TV_SHELLS`).
- `packages/api-client` — сгенерированный клиент `api.<модуль>.<метод>` (`swagger-typescript-api`, `moduleNameIndex: 1`), единственный файл `src/generated/index.ts` закоммичен.
- `packages/release-parser` — парсер имён релизов + корпус (`corpus/*.json`, снимки `corpus/__snapshots__/*.jsonl`, `pnpm accuracy`); видео-семантика снимается в T3.11.
- `packages/i18n` — `ui.json` × {`en_US`, `ru_RU`, `zh_CN`}; `packages/demo` — типизированный мок API для демо-сборок (`router.ts`, `coverage.ts`); `tokens`, `eslint-config`, `tsconfig` — общие.
- Тесты — vitest, рядом с кодом (`*.test.ts`); фикстуры — реальные дампы внешних API, не выдуманные.

## Конвенции

- **Три класса модулей** (спека §3.1): *pristine* — не знают домена (`engine/`, сеть, auth/users/profiles, бэкапы, уведомления, индексеры, `focus/`, `platform/`, токены, конфиги) — не трогаем, мержим из upstream; *adapted* — мелкие правки на швах; *rewritten* — заменяем целиком. Правка в pristine — только отдельным коммитом с трейлером `Upstream-Mergeable: true` и причиной в теле.
- **Каталог = ключи, без FK.** Никаких `references()` на сущности каталога и никаких таблиц каталога — только ключи в колонках и блобы в `meta_cache` (спека §3.3); второй провайдер подключается другим префиксом ключа.
- **Deezer `preview` не использовать** (условия пользования, спека §4.2); данные Deezer в LLM не передаются.
- `packages/api-client/src/generated/index.ts` закоммичен и правится только через `pnpm generate:api`; после правки маршрутов или DTO диффа повторной генерации быть не должно.
- **i18n** — три локали всегда парны, псевдо-локаль проходит (`pnpm i18n:check`). Новые ключи: EN → RU (владелец) → ZH (черновик агентом, ревью владельца до мержа).
- **Коммиты** — conventional (`commitlint.config.mjs`), на английском, id задачи в заголовке: `feat(server): audio-only HLS (T3.7)`. PR на английском: заголовок = задача, тело = What / Tests (вывод команд) / Deviations from plan. Всё через PR в `main`; мержит только владелец. Ветки: M0, M1, M2, T7.1 — отдельные ветки → PR в `main`; M3–M6 — долгоживущая `mvp/domain`.
- AGPL-3.0 с атрибуцией Torsher: лицензионные заголовки и `THIRD_PARTY_LICENSES` не удалять; при добавлении зависимости — строка туда же.

## Things Claude gets wrong

- **«Наводит порядок» в pristine-модулях**: переименовывает `torsher-engine`, `@torsher/*`, `X-Torsher-Request-Id`, `torsher.panel.language` — нет, это один механический коммит после первого релиза (спека §15.9).
- **Добавляет FK или таблицы для каталога** «чтобы было правильно» — нарушает решение §3.3 и ломает путь ко второму провайдеру.
- **Кладёт в корпус парсера ссылки или ключ индексера**: в ответах Jackett ключ сидит в `Link`/`Details`/`BlackholeLink`. В `corpus/music-*.json` — только `title`, `seeders`, `size`, `category`, `files`; тест на `http|apikey` = 0.
- **Переносит видео-пороги в музыку**: `isWatched` (`services/torrents/playback.ts`) считает просмотренным всё короче 300 с сразу после старта — для треков это каждый трек. Правило завершения — спека §7.5: ≥ 95 %, либо ≥ 30 с и < 5 % до конца; seek не считается.
- **Пишет фикстуры «от головы»** — фикстуры Deezer и LRCLIB только реальные дампы (`curl`), дата в комментарии.
- **Редактирует `generated/index.ts` руками** или «чинит» клиенты в окне переключения API (после T3.8 и до T5.7/T6.5 `pnpm typecheck` репо красный по плану — порог тогда по пакету, правило 2).
- **Забывает псевдо-локаль** — ключ добавлен в `en_US`, но не в `zh_CN`; `pnpm i18n:check` — ворота, а не предупреждение.
