# Spec: Magnitola MVP

Status: decided · draft 2026-12-29, флаги §15 сняты владельцем 2026-12-30, правки по плану 2026-12-30 (корпус ≥ 150, `transfer` удаляется целиком) · из `intent/intent.md` (decided). Стадия 2 по playbook — Design: требования и дизайн, из которых `plan.md` назовёт файлы, порядок и тесты. Решения по реализации принимаются здесь; флаги владельцу и их решения — журнал в §15.

## 1. Границы (из intent)

| В MVP | После MVP | Удаляется из форка |
| --- | --- | --- |
| Витрина: дом, каталог (жанры, чарты, подборки), поиск (кириллица/латиница), страницы артиста и релиза | Follow (правила, download/notify, замена релиза, расписание) | HTTP-аддоны (Stremio-совместимые) |
| Источник метаданных Deezer + тексты LRCLIB | Плейлисты с порядком треков | Импорт Sonarr/Radarr (`transfer`) |
| Экран «Источники», музыкальный парсер имён, ранжирование релизов | Gapless, ReplayGain, crossfade | Simkl, MDBList (`simkl`, `externalLists`) |
| Плеер: последовательное воспроизведение, очередь, транскодинг при необходимости, тексты | Обложки LG webOS и Android TV (код сохраняется, не выпускается) | Рейтинги IMDb (`ratings/imdb`) |
| Keep, библиотека с read-only индексацией, коллекции альбомов/артистов | Биографии (Wikipedia), кредиты (Discogs) | Эндпоинты Follow, расписание, импорт истории |
| Профили, дневник, списки, оценки, «Для двоих», «Слушать вместе», гости и запросы | Импорт истории, синк ListenBrainz | |
| Панель: мастер, источник метаданных, сеть, хранилище, библиотека, загрузки, уведомления, бэкапы, логи, спидтест | Jellyfin-совместимость для музыкальных клиентов, импорт из Lidarr | |
| Только веб (десктоп и мобильный web) | | |

## 2. Термины и доменная модель

Внутренние имена меняются вместе с доменом — это осознанный расход с upstream в доменных модулях (решение владельца 2026-12-30, §15.1).

| Torsher | Magnitola | Смысл |
| --- | --- | --- |
| title (movie/series) | **release** | Каталожная единица: альбом, EP или сингл. Имеет детали, треклист, файлы в библиотеке, состояние прослушивания, оценки, записи дневника. |
| season | **disc** | Диск внутри релиза (`CD1`, `disk_number`). |
| episode | **track** | Трек: номер, название, длительность, позиция в релизе, explicit. |
| person (actor/director) | **artist** | Артист: своя страница, дискография, топ-треки, похожие. Может входить в коллекцию. |
| cast/crew | contributor | После MVP (Discogs). |
| kind: movie/series/cartoon/anime | **releaseType**: `album`/`ep`/`single` | `record_type` из Deezer. |
| voice-over studio / translation type | edition / source | После MVP (правила Follow). В MVP только парсер и отображение. |
| certification (age rating) | **explicit** | Флаги Deezer: `explicit_lyrics`, `explicit_content_lyrics`, `explicit_content_cover`. |
| subtitle | **lyrics** | Текст трека: synced (LRC) или plain, из LRCLIB или из тегов файла. |
| collection (список фильмов) | **collection** | Список домохозяйства из релизов и артистов; без порядка воспроизведения в MVP. |
| watch / diary entry | **listen** | Запись дневника: профиль, трек, дата, заметка, источник (auto/manual). |
| watched mark | **listened** | Трек/релиз прослушан; правило завершения — §7.5. |
| library title file (version) | **release file set** / version | Одна версия релиза в библиотеке: набор аудиофайлов (+cue), единая сущность для выбора версии. |

Сущности и ключевые атрибуты (без деталей хранения — §3.3):

- **Artist** — внешний ID (`deezer:artist:27`), имя, фото (набор размеров), число фанатов, `rank`.
- **Release** — внешний ID, тип (`album|ep|single`), название, артист(ы), дата выхода, лейбл, жанры, длительность, число треков, обложка, explicit-флаги, `rank`; **треки**: позиция, диск, название, длительность, explicit, `rank`, ISRC, `gain`, `bpm`, contributors (feat.).
- **Catalog cache** — те же объекты в персистентном кэше с `fetched_at` и TTL (§4.4).
- **LibraryRelease** — релиз, у которого есть файлы: библиотека, версия(и), файлы, cue, состояние сканирования.
- **ParsedRelease** — результат парсера имён (§5.1); **SourceCandidate** — релиз из индексера, привязанный к релизу каталога с уверенностью.
- **Torrent** — как в Torsher (hash, файлы, выбранное, состояние, приватность), домен-независим.
- **Profile / User / Device / GuestAccount** — как в Torsher.
- **Listen** — профиль, трек (и релиз), timestamp, источник, заметка; **PlaybackState** — профиль × релиз × трек: позиция, длительность, обновлён.
- **Rating** — профиль × (release | track) × 1..10; **List membership** — listen later / favorite / dropped × профиль.
- **Collection** — домохозяйство, название, элементы (release | artist), видимость профилям, показ на доме.
- **Lyrics** — трек × источник (lrclib | embedded), тип (synced | plain), текст, смещение профиля.
- **ExplicitGate** — возрастное ограничение профиля → скрыть/пометить explicit-треки и обложки.

## 3. Архитектура форка

### 3.1 Принцип трёх классов модулей

1. **Pristine (не трогаем, мержим из upstream).** Всё, что не знает о домене: Go-движок `engine/`, сетевой слой, уведомления, бэкапы, auth/users/profiles/devices/guests/pairings, watch together, индексеры/Torznab/Newznab/Usenet, спидтест, диагностика, обновления, логи, хранилище, ТВ-инфраструктура (focus, platform, shells), `tokens`, `eslint-config`, `tsconfig`.
2. **Adapted (малые правки на швах).** Модули, которые хранят ссылки на `title`/`episode` в своих таблицах или DTO (дневник, списки, оценки, коллекции, playback state, Jellyfin-слой, maintenance): меняем типы ссылок на `release`/`track`, не переписывая логику.
3. **Rewritten (заменяем целиком за швом).** Каталог-провайдер (было `tmdb`), identity/поиск по каталогу, парсер имён, мэтчер файлов, sources/ranking, library scan/recognize/layout, subtitles→lyrics, demo-данные, сайт/доки, страницы витрины (Title→Release, Person→Artist, Files, Catalog, Home, Search, Sources, Mine-разделы).

Правило для плана: правки в классе 1 допустимы только как отдельные коммиты с пометкой `upstream-mergeable`, чтобы конфликт при мерже был виден сразу.

### 3.2 Карта модулей

Как устроен сервер (важно для плана): `main.ts` — только бутстрап процесса (restore → `migrateDb` → планировщики → `createApp` → `listen`); маршруты регистрирует `app.ts` → `routes/api.ts`, где каждый плагин получает свой префикс (`/catalog`, `/home`, `/titles`, …). Внедрения зависимостей нет — синглтон-модули, `getDb()` из `db/index.ts`, `config` с lazy-геттерами. Auth — per-route хуки (`requireViewer`, `requireOwner`, `requireStream`, `requireTitleAccess`); единственное внедрённое состояние — `app.decorate('watchTogether')`. OpenAPI: `scripts/openapi.ts` → `apps/server/openapi.json` (gitignored) → `packages/api-client/scripts/generate.ts` (`swagger-typescript-api`, `moduleNameIndex: 1` → `api.catalog`, `api.home`) → единственный сгенерированный файл `packages/api-client/src/generated/index.ts` (33,7 тыс. строк, закоммичен).

Сервер (`apps/server/src`):

| Модуль | Класс | Что делаем |
| --- | --- | --- |
| `main.ts`, `app.ts`, `routes/api.ts`, `middleware/auth.ts`, `scripts/openapi.ts` | adapted (минимально) | только замена вызовов purge и `requireTitleAccess` → `requireReleaseAccess` (explicit-гейт) |
| `services/tmdb/{client,discover,home,recommendations,find,identity,mappers,index,certification,episodeGroups,tracker,credentials}` | **rewrite** → `services/catalog/` | провайдер-интерфейс + `deezer.ts`; `identity` → артист+релиз; `certification` → explicit-флаги; `episodeGroups` и `recommendations` по TMDB-сигналам — удалить; `credentials` (шифрование ключа) — сохранить как образец для будущих Discogs-токенов |
| `services/tmdb/cache.ts` (`meta_cache`, `withMetaCache(key, ttl, load, allowStale)`) | adapted → `services/catalog/cache.ts` | нейтрален к провайдеру; сделать потолок (`MAX_CACHE_AGE_MS`) настройкой, а не константой условия TMDB |
| `dto/{catalog,home,titles}.ts` | rewrite | `ReleaseCard`/`ArtistCard`/`TrackCard`, `ReleaseDetails`, `Track`; домашние ряды без TMDB-перечня |
| `routes/{catalog,home,titles,images}.ts` | rewrite | `titles` → `releases`, `artists`; `images` — размеры 250/500/1000 и новая схема URL |
| `routes/{collections,guestRequests,playback,usenet,settings}.ts`, `services/{usenet/import,newznab/search,watchTogether/access,guestRequests/index,net/check,overview/index,profiles/access}.ts` | adapted | `titleId→releaseId`, `episodes→tracks`; `settings` — `checkTmdbKey/saveTmdbKey` → статус и TTL источника каталога; `net/check` — хосты `api.deezer.com`, `lrclib.net`; `profiles/access` — explicit вместо возрастного рейтинга |
| `services/{ratings/{index,tmdb,externalIds},mine/*,library/{recognize,match,linker,home,images},sources/*,library/scan.ts,library/layout.ts}` | rewrite / heavily adapted | рейтинги IMDb/TMDB → `rank` Deezer (без `posterRatings`); `mine` — убрать `cachedTvAiring`/`seasonKey`, «новые эпизоды», расписание; `recognize/match/sources` — музыкальный identity и matching (§5) |
| `services/{follow/*,transfer/*,simkl/*,externalLists/*,addons/*,titleCleanup,libraryMaintenance/*,jellyfin/*,ratings/imdb}`, `routes/{follow,arrTransfer,transfer,simkl,externalLists,httpAddons,addonViewer,jellyfin,jellyfinImport,profileImports,libraryMaintenance,titleCleanup}.ts`, CLI `export`/`import` | **delete** | восстановление из истории upstream при возврате функций; `libraryNotify` (уведомления Jellyfin/Plex) при этом остаётся; из `services/transfer/` до удаления переносятся `diaryTimeZone.ts` → `services/mine/` (дневник) и `movePersonalSpace` → `services/profiles/` (перенос личных данных при удалении профиля) — решение владельца 2026-12-30, план T2.3 |
| `services/subtitles/*`, `routes/subtitleSettings.ts`, `services/media/subtitles.ts` | rewrite → `services/lyrics/` | LRCLIB + встроенные тексты; смещения — `subtitle_offsets` → `lyrics_offsets` |
| `db/schema.ts`, `db/migrations/*`, `db/migrations.test.ts`, `config.ts`, `cli.ts`, `scripts/standData.ts` | rewrite/adapted | §3.3; `config` — убрать `tmdbAccessToken`/`tmdbAppKeyPath`, добавить настройки каталога |
| `engine/` (Go, формат-agnostic), `services/{engine,torrents(index: add/acquire/prepareStream),storage,backups,logs,updates,notifications,users,guests,devices,speedtest,diagnostics,setup,indexers,torznab,newznab}`, `services/library/{files,folders,status,stream,link}`, `routes/{stream,library(файлы)}.ts` | pristine | см. §6–7 |
| `services/library/{scan,linker,layout,thumbs,probe}.ts`, `services/torrents/{order,playback}.ts`, `services/media/{probe,decide,hls,sessions,inputSafety}.ts`, `torrents/media.ts` (MIME) | adapted | музыкальные ветки: расширения и `.cue`, `planVideos`, раскладка, обложка из тегов, аудио-поля пробы, audio-only HLS, whitelist демуксеров ffmpeg, пороги завершения |
| `services/segments` (intro/credits skip) | delete | видео-семантика |

Пакет `packages/release-parser`: сохраняются каркас и утилиты — `tokenize` (токены с группами скобок, сегментами ` / `, `afterPipe`), `ParseContext` (claims + confidence), `normalizeTitle`, `titleKey`, `transliterate`, `extensionKind`, harness корпуса (`corpus/*.json`, снимки `__snapshots__/*.jsonl`, пороги ≥ 90% по полю и ≥ 150 случаев для музыкального корпуса — снижено из ≥ 300 решением владельца 2026-12-30, `pnpm accuracy`). Заменяются: правила (`rules/*`), `parse.ts`, `match.ts` (`matchTitle` → `matchRelease`), `files.ts` (`matchFiles` → `matchAudioFiles`), `resolution.ts`/`studios.ts`/`numbering.ts` → `formats.ts`/`editions.ts`/`discs.ts`. Сегодня парсер прямо отбраковывает музыку (`match.ts:232-236`: `ost|score|soundtrack|саундтрек` вместе с `mp3|flac|ape|lossless` → `low`/`content`), а `kind` умеет только `movie|series`.

Идентификаторы: `parseCatalogId`/`toCatalogId` (`services/tmdb/mappers.ts:105-109`, импортируются 28 и 12 файлами) → `parseReleaseId`/`toReleaseId` с regex `^(deezer):(album|artist|track):(\d+)$`; ошибки `TmdbError{config|not_found|unavailable}` → `CatalogError` тех же видов (маппинг в `routes/catalog.ts:61-75` сохраняется).

Витрина (`apps/tv/src`, ≈22 тыс. строк generic / ≈36 тыс. domain):

| Модуль | Класс | Что делаем |
| --- | --- | --- |
| `focus/` (1,2 тыс.), `platform/` (0,8 тыс.), `diagnostics/` (3,9 тыс.), `session.ts`, `api.ts`, `usePairing`, страницы `Connect/Profiles/Settings/About/Guest*/WatchTogether` (≈2,4 тыс.), `AppRail/AppLoader/AppIcon/PinPad/QrCode/AppScreensaver/SpeedtestPanel/OptionsPanel/SearchField/SidePanel` и пр. (≈3,7 тыс.), OSD семейство плеера `PlayerOsd/PlayerLamp/PlayerBuffering/PlayerTimeline/PlayerTracks/PlayerSettings/WatchTogetherControls/…` (≈3,4 тыс.), `usePlayback` (ядро транспорта), `useHls`, `usePlayerFullscreen`, `useScreensaver*`, `useSpeedtest`, `useWatchTogether`, `BackdropLayer`, `ContentRow` (горизонтальная лента) | pristine | без изменений; `BackdropLayer` остаётся — на вход подаётся размытая обложка/фото |
| `PosterCard/PosterSkeleton/AllCard` (2:3 как `padding-top: 150%`), `HeroPanel` (backdrop + logo 760×200), `PlayerStage/PlayerPauseScreen` (logo поверх still), `PersonCard`, `useRowFit/lib/rowFit` (высоты рядов от `--poster-width: 240u`), `MinePage` + `mine/*` (5,4 тыс.), `PlayerPage` (4 тыс.: убрать `PlayerEpisodes`, `PlayerUpNext` → очередь треков), `SourcesScreen/SourceRow/ReleasePanel/KnownTorrentRow` (фильтры: кодек → формат, студия → издание/лейбл), `CatalogPage` (фильтры года/рейтинга → жанр/тип), `SearchPage`, `lib/{continue,sources,catalogFilter}` (~1 тыс.), `lib/player` (0,7 тыс.) | adapted | квадратные обложки (`--cover-ratio: 1`), метки «релиз/трек», очередь вместо «следующей серии» |
| `TitlePage` (3,1 тыс.) → `ArtistPage` + `ReleasePage`, `PersonPage` → `ArtistPage`, `ResolvePage` (сезон/эпизод → релиз) → `TrackResolvePage`, `FilesPage` (1,2 тыс. — файлы по эпизодам → треки/cue), `Episode{Card,Row,List,ListCard}`, `ContinueCard/NewEpisodeCard/ScheduleCard`, `TitleActions`, `FollowPanel` (удалить), `useCatalog*`, `useTitle*`, `useEpisodeActions`, `resolveEpisode` (0,5 тыс.), `useContinuePlayback`, `useHome`, `useMine*`, `HomeVideoPage` + `AlbumCard` (0,7 тыс., «домашнее видео» — удалить), `demo/**` (5,7 тыс.), `titleActions.ts` | **rewrite** | новая album-страница как надмножество: треклист + версии + действия |
| `packages/demo` (`titles.ts` — 28 фильмов, `art.ts` — SVG 2:3/16:9, `router.ts`, `coverage.ts`) | rewrite | синтетический каталог музыки: ≈40 артистов, ≈120 релизов, ≈1 000 треков; обложки 1:1; роуты под новые эндпоинты |

Панель (`apps/web/app`, страницы — 13-строчные обёртки над `*View`; ≈37,5 тыс. generic / ≈13 тыс. domain-infra / ≈14 тыс. domain-content):

| Модуль | Класс | Что делаем |
| --- | --- | --- |
| `components/ui` (4,1 тыс., shadcn-vue), `settings/` кроме перечисленных ниже (backups, network, storage, torrent-engine `Torrent*Card`, subtitles-карточки), `people/` (5,3 тыс.), `notifications/`, `overview/`, `logs/`, `maintenance/`, `wizard/`, `shell/`, `updates/`, `auth/`, `storage/`, корневые `QrCode/LoadingButton/…`, generic-композиты (2,4 тыс.), `lib` generic (1,8 тыс.), `services/api`, Nitro-прокси, `plugins/i18n` | pristine | |
| `components/downloads/` (3,5 тыс.), `components/sources/` (3,7 тыс.), `composables` infra (2,1 тыс.: `useTorrents`, `useSources`, `useDownloadStatus`, `useIndexer*`), `components/library/` (1,7 тыс.: `FixMatchDialog` → подбор релиза/трека), `components/collections/` (0,9 тыс.: элементы-релизы/артисты), `components/settings/{FollowDefaultsCard,FollowAudioCard,FollowNumberCard,ImdbDatasetCard,MetadataKeyCard,ExternalLists*,LibraryNotify*}` (≈2,3 тыс.), `settings/metadata.vue`, `lib/{follow,releaseMeta,indexerStatus,torrents,downloadStatus}` | adapted | метки и имена файлов для музыки; follow-карточки удалить (post-MVP); `MetadataKeyCard` → «Источник каталога: Deezer, статус, TTL, слить кэш»; `ImdbDatasetCard` удалить; `ExternalLists*` удалить |
| `components/follow/` (4,7 тыс.), `composables` content (`useFollows/useFollowText/useFollowActivity/useTitleCleanup`, 1,2 тыс.), `history/`, `TitleSearch/TitlePreviewDialog` (→ `ReleaseSearch/ArtistSearch`), `settings/follow.vue`, `pages/follow/*`, демо-хендлеры follow/people-import/maintenance | **delete / rewrite** | Lidarr-импорт — после MVP |

Оболочки ТВ: `apps/tv-shell-webos` (экран адреса → `${base}/api/health` → редирект в витрину; без доменной логики) и `apps/tv-shell-android` (Compose + WebView + ExoPlayer `NativePlayer`; единственное видео-специфичное — `containSize()/fit(VideoSize)`) — pristine; в MVP не выпускаются (флаг в release-пайплайне, §12).

i18n (`packages/i18n`): один `ui.json` на локаль, 4 107 листовых ключей, 42 пространства, `panel.*` — 2 783 ключа; тесты требуют структурной идентичности локалей и прохождения псевдо-локали. Для Magnitola: пространства `follow` (150) и `follow.ts` (рендер 7 видов уведомлений) удаляются; `title/sources/catalog/player/mine/home` перерабатываются; `subtitleLanguages` → `lyrics`; новые — `artist`, `release`, `lyrics`.

### 3.3 Схема БД

Решение: **схема начинается с чистого листа** — одна начальная миграция вместо 71 последовательной (и 71 snapshot); пути обновления с баз Torsher нет и не нужно: новый `when` сделал бы чужую базу «behind» и drizzle пошёл бы создавать таблицы поверх существующих.

**Ключевой факт инвентаризации (2026-12-29):** в `apps/server/src/db/schema.ts` (81 таблица) нет таблиц title/season/episode/person. Каталог хранится как непрозрачные ключи — `titleId: text = "tmdb:<movie|tv>:<id>"` — плюс целочисленные `season`/`episode`; ни одного `references()` на сущности каталога, все FK идут на `profiles`, `users`, `torrents`, `follows`, `libraries`, `library_folders`, `media_files`, `collections`. Данные персон/жанров живут только в `meta_cache` под ключами `tmdb:person:…`. Комментарий в схеме это подтверждает: *«title_id — catalog ID, until titles have their own table»*.

**Решение: Magnitola сохраняет паттерн ключей.** `releaseId = "deezer:album:<id>"`, `artistId = "deezer:artist:<id>"`, `trackId = "deezer:track:<id>"` (там, где нужна стабильная идентичность трека: тексты, «любимый трек»), `disc` и `track` (номер) — вместо `season`/`episode`. Блобы ответов — в `meta_cache` с ключами `deezer:<kind>:<id>[:…]:v{N}`; смена формы — суффиксом версии, как в Torsher. Это дёшево, проверено Torsher и дружит со вторыми провайдерами: другой префикс, а соответствие ID — через `release_external_ids` (бывший `title_external_ids`).

Таблицы:

- **Удалить (кино-специфика):** `title_voices`, `follows`, `follow_profiles`, `follow_seasons`, `follow_episodes`, `follow_anime_rejections`, `tracked_topics`, `tracker_episodes`, `release_blocklist`, `external_lists`, `external_list_decisions`, `simkl_connections`, `simkl_outbox`, `simkl_receipts`, `http_addons`. Восстановление — из истории upstream, когда вернутся Follow/импорт.
- **Переработать (колонки с кино-допущениями):** `meta_cache` (ключи и payloads), `title_aliases` → `release_aliases` (имена для поиска релиза), `title_external_ids` → `release_external_ids`, `collection_titles` → `collection_items` (элемент `releaseId` | `artistId`), `title_progress` → `track_progress` (`releaseId`, `disc`, `track`, `trackId`; без `voiceStudio/voiceType`), `profile_titles` → `profile_releases` (`releaseId`; избранное трека — отдельной таблицей `profile_tracks`), `diary_entries`/`diary_seen`/`manual_diary_requests` (`releaseId`, `disc`, `track`, `trackId`; `origin` без letterboxd/trakt/simkl; `rewatch` → `replay`), `viewing_attempts`/`viewing_bindings` (→ `listening_attempts`), `rewatch_cycles`/`cycle_progress`/`cycle_playback_facts` (→ `replay_cycles…`), `mine_title_preferences` → `mine_release_preferences`, `playback_preferences` (без `subtitles`), `media_files` (`titleId/season/episode/episodeTo` → `releaseId/disc/track/trackTo`, `version` остаётся, добавить `cue` json со смещениями треков), `torrents` (`titleId` → `releaseId`, убрать `animeBinding`), `torrent_updates`, `usenet_jobs` (`releaseId`, `track`), `maintenance_*` — удалить в MVP (завязаны на Follow), `library_folders.hint` (auto/movies/shows → auto/albums), `libraries.kind` (video/home → music/untagged), `guest_media_requests`/`guest_request_runs` (`releaseId`, без `episodes`), `library_notify_*` (оставить: уведомления Jellyfin/Plex о изменениях библиотеки — в MVP; `bindings[].branch` → `music`), `profiles.posterRatings` (убрать tmdb/imdb), `profile_imports`/`profile_import_rows` — удалить в MVP.
- **Сохранить (логика без изменений; переименования — по таблице §11):** `users`, `profiles` (кроме `posterRatings`), `devices`, `device_pairings`, `guest_accounts/sessions/pairings/libraries/invitations`, `net_routes`, `server_settings`, `server_versions`, `notifications`, `notification_channels`, `watch_events`, `watch_states` (позиция по файлу торрента — домен-независима), `subtitle_offsets` → `lyrics_offsets`, `indexer_managers`, `indexers`, `storage_moves`, `storage_policy`, `library_hidden_profiles`, `media_analysis`, `shared_watchlist_permissions`, `viewing_start_receipts` → `listening_start_receipts`, `mine_profile_preferences` (переименовать значения `startSection`), `collections`.

Сопутствующие правки: `db/migrations.test.ts` — удалить ~25 поэтапных тестов сохранения данных, оставить структурный тест журнала; `services/backups/preUpdate.test.ts` (`OLD_COUNT`); `migrationsBefore(N)`-фикстуры; `scripts/standData.ts` — список имён таблиц для очистки (238–266) и ключи настроек (`externalLists.mdblist`, `subtitles.%`, `maintenance%`). `scripts/seed.ts` создаёт только владельца `dev` — без изменений. `db/prepare.ts` — мемоизатор prepared statements, не про миграции.

## 4. Провайдер каталога (Deezer)

### 4.1 Контракт

Каталог доступен серверу и клиентам только через один интерфейс `CatalogProvider`; DTO наружу — доменные объекты §2, не формы Deezer. Это позволяет после MVP добавить Discogs/Wikipedia отдельными провайдерами-дополнениями и не трогать потребителей.

| Метод | Вход | Выход | Deezer (MVP) |
| --- | --- | --- | --- |
| `homeRows()` | — | упорядоченные ряды: топ-треки, топ-альбомы, топ-артисты, каналы жанров, подборки редакторов | `/chart`, `/editorial`, `/editorial/{id}/charts`, `/artist/{id}/playlists` → `/playlist/{id}` |
| `genres()` | — | список жанров (`id`, `name`, обложка) | `/genre` — 25 записей (проверено 2026-12-30); `id 0` — псевдожанр «все», пропускаем |
| `browseGenre(genreId, kind)` | жанр, kind: artists/releases/tracks/playlists | элементы жанра | `/chart/{genreId}/{kind}` (с `position`), `/editorial/{genreId}/charts`. **Не** `/genre/{id}/*` — отдаёт один и тот же нерелевантный список с `null`-полями (проверено 2026-12-29) |
| `search(q, kinds)` | запрос, типы | artists / releases / tracks | `/search/artist`, `/search/album`, `/search/track` (`limit`, `index`, `strict`) |
| `artist(id)` | внешний ID | Artist | `/artist/{id}` |
| `artistReleases(id, type)` | тип | список Release-карточек | `/artist/{id}/albums` + фильтр по `record_type` |
| `artistTopTracks(id)`, `artistRelated(id)` | — | треки / артисты | `/artist/{id}/top`, `/artist/{id}/related` |
| `release(id)` | — | Release с треками | `/album/{id}` |
| `track(id)` | — | Track | `/track/{id}` |
| `image(ref, size)` | ссылка на картинку, размер | байты + content-type + cache-control | `cdn-images.dzcdn.net` через прокси |

Внешние ID — строки с префиксом источника (`deezer:artist:27`), чтобы вторые источники не конфликтовали.

### 4.2 Мэппинг Deezer → домен

| Домен | Deezer | Примечание |
| --- | --- | --- |
| Artist.name | `name` | не локализуется |
| Artist.photo | `picture_{small,medium,big,xl}` | квадрат 56…1000; URL строится из `md5_image` |
| Artist.popularity | `rank`, `nb_fan` | `rank` ≈ 0…1 000 000, внутренняя шкала Deezer |
| Release.type | `record_type` (`album`/`ep`/`single`) | приходит в `/artist/{id}/albums` |
| Release.label / date / genres | `label`, `release_date`, `genres.data` | |
| Track.position / disc | `track_position`, `disk_number` | |
| Track.explicit | `explicit_lyrics` | на релизе — `explicit_content_lyrics/_cover` |
| Track.contributors | `contributors[]` | только feat.; авторы/продюсеры — после MVP |
| Track.gain / bpm / isrc | `gain`, `bpm`, `isrc` | `gain` — кандидат на нормализацию громкости после MVP |
| Track.preview | `preview` | **не использовать** (условия Deezer) |
| Genre | `/genre` → `id`, `name`, `picture_*` | имена не локализуются (английские; `id 0` — «Alle») → ru/zh — своя таблица по `id` в `packages/i18n` |

### 4.3 Ограничения Deezer и следствия

- **Нет discover-фильтров** (год, рейтинг, страна, сортировка) как у TMDB. Каталог MVP = страницы жанров с вкладками артисты/релизы/треки + чарты + подборки редакторов; фильтры года/типа работают только внутри полученной страницы (клиентски). Полноценный отфильтрованный каталог — после MVP с Discogs (CC0) как индексом изданий.
- **Нет эндпоинта новинок и дат будущих релизов** → ряда «новинки» и расписания в MVP нет (Follow после MVP будет находить релизы по фиду индексеров).
- **Нет биографий, текстов, полных кредитов** → в MVP не показываем (Decisions Q2a); тексты — LRCLIB.
- **Жанровые подресурсы `/genre/{id}/*` нерабочие** (одинаковый нерелевантный список артистов на любой жанр, `albums`/`tracks` — `InvalidQueryException`). Страница жанра строится на `/chart/{genreId}/*` и `/editorial/{genreId}/charts`; план обязан зафиксировать фактическую полноту ответов в fixture-тестах, чтобы не строить UI на полях, которых нет.
- **Подборки редакторов** — `/playlist/{id}` даёт `creator`, `description`, `nb_tracks`, `picture_*`, `tracks.data` с `rank`; в MVP показываются как ряды карточек треков (карточка ведёт на релиз с выбранным треком), без сохранения в «Моё».

### 4.4 Кэш (решение Q3: персистить до 180 дней)

- Персистентный кэш в SQLite: таблицы объектов каталога (artist/release/track) с `fetched_at`; TTL по видам:

| Вид | TTL | Почему |
| --- | --- | --- |
| чарты, подборки, топ-треки | 24 ч | меняются ежедневно |
| поиск | 7 сут | ответы стабильны, но их много |
| артист, релиз, трек | 30 сут | выход релиза меняет дискографию, но редко |
| картинки | 180 сут по md5 + размер | URL содержит хэш контента; CDN сам даёт 150 дней |
| глобальный потолок | 180 сут | как у Torsher с TMDB; TTL — множитель в настройках панели |

- При недоступном Deezer: объекты старше TTL, но младше потолка, отдаются с пометкой `stale`; личные ряды, библиотека, коллекции работают без каталога. Кнопка «Слить кэш» в панели — на случай претензий.
- Картинки: сквозной прокси без диска, как `routes/images.ts` у Torsher (`Cache-Control: public, max-age=15552000, immutable`, `nosniff`); размеры 250/500/1000 вместо TMDB-перечня `w185…original`; имя файла в URL содержит md5 контента, поэтому инвалидация не нужна.
- Условия: превью не проигрываем; данные Deezer не передаются в LLM; на экране About — атрибуция Deezer (заменяет атрибуцию TMDB).

### 4.5 Лимиты и параллелизм

Замер (intent, Приложение B): 60 запросов при 20 параллельных — без 429; заголовков rate-limit нет. Ставим собственный лимит: ≤ 8 одновременных запросов к Deezer, ≤ 4 к LRCLIB, повтор с экспоненциальной паузой на 429/5xx, пауза ≥ 1 с между постраничными запросами. Поиск — три эндпоинта на запрос, дебаунс на клиенте 300 мс, не более 1 «в полёте».

## 5. Парсер имён релизов и выбор источника

### 5.1 Контракт парсера

`parseMusicRelease(raw: string): ParsedMusicRelease` — поля: артист(ы), название, год, тип (`album|ep|single|live|remix|compilation|deluxe|remastered|soundtrack|unknown`), формат (`FLAC|MP3|AAC|OGG|Opus|WAV|APE|Wv|DSD`), битрейт (`320|256|V0|V2|…`), битность/частота (`24bit`, `96kHz`), источник (`WEB|CD|Vinyl|SACD|DVDAudio|Cassette|Radio`), `imageCue` (флаг «image+.cue»), диски (число или `CD1/CD2`), группа/лейбл, флаги (`promo`, `deluxe`, `explicit`), `confidence` по полям, `unparsed[]`. Каркас (tokenize → normalize → rules → parse, corpus + snapshots) сохраняется из `packages/release-parser`; правила и корпус — новые.

Корпус (Decisions Q14): ≥ 150 реальных имён (решение владельца 2026-12-30 — порог снижен; в intent было «100–200», в Torsher ≥ 300), два стиля (Rutracker/RuTor «Артист - Альбом [Edition] (Год) FLAC»; западный «Artist - Album (Year) [FLAC] 24bit 96kHz»). Скрипт сбора — поиск через UI-эндпоинт Jackett (`/api/v2.0/indexers/all/results`; torznab за прокси заказчика закрыт — проверено 2026-12-30) по списку артистов и словам формата, сохранение только заголовков; в Jackett заказчика один индексер (RuTor), поэтому второй стиль размечается вручную по публичным конвенциям; снимки в `packages/release-parser/corpus/music-*.json`.

### 5.2 Мэтчер файлов релиза

- Аудио: `flac mp3 m4a aac ogg opus wav wv ape dsf dff`; служебные: `cue log jpg png jpeg webp txt sfv md5`.
- Трек из имени: `NN - Title.ext`, `NN. Title.ext`, `CD1/NN - Title`, `Disc 1/…`; диски из каталога или из тегов.
- **image+.cue**: треки — диапазоны внутри одного образа (парсинг cue: `FILE`, `TRACK`, `INDEX 00/01`). В MVP образ не режем: воспроизведение трека = seek по смещению, Keep хранит пару «образ + cue» и таблицу смещений (§6.3).
- Теги: `music-metadata` (ID3v2, Vorbis, FLAC, MP4, APE) — артист/альбом/трек/диск/год/обложка; при пустых тегах — из имени файла.
- Сверка полноты: число аудиофайлов против числа треков релиза в каталоге; расхождение — предупреждение на экране «Файлы».

### 5.3 Ранжирование кандидатов

Порядок: (1) версия, которую слушали последней; (2) лучший по правилам: формат (`Lossless 24bit > Lossless > 320 > 256 > V0 > …`), источник (`WEB > CD > Vinyl` — настраивается), целостность (число треков совпало, есть cue/log), сиды, размер; (3) неподтверждённые совпадения — после подтверждённых, не выбираются автоматически. Уверенность совпадения имени: артист + название + год совпали → `confirmed`; частично → `unsure`; иначе `unmatched` с ручным выбором (как в Torsher).

## 6. Библиотека и файлы

Пайплайн Torsher (ссылки — `apps/server/src`): `scanFolder` (`library/scan.ts:334`, старт и каждые 12 ч) → `listVideos` → `applyScan` (`:149`) → `queueProbe` (`library/probe.ts:171`) → `queueMatch` (`library/match.ts:542`) → `releaseGroups` → `matchGroup` → `findTitle` (`:213`) → `planFiles` (`:268`); Keep: `setRetention('keep')` → `syncLibrary` (`library/linker.ts:1254`) → `linkTorrentImpl` → `planVideos` → `placeVideo` → `placeFile` (`library/link.ts:60`) → `registerVideo`. Torrent-level двойник матчинга: `queueRecognition` → `recognizeRelease` (`library/recognize.ts:243`).

### 6.1 Скан

- Библиотеки получают `kind = 'music'` (вместо `video`; `home` уходит без аналога — решение §15.11). `listVideos` (`scan.ts:75`) сегодня оставляет только `extensionKind === 'video'` (`:89`) — для музыки пропускаются `audio` (в таблице `packages/release-parser/src/files.ts:11–46` уже есть `mka ac3 eac3 dts aac flac mp3 wav ogg opus m4a`) плюс добавляемые `.wv .ape .dsf .dff`; `.cue .log .jpg .png .webp .sfv .md5` — сайдкары, не медиа.
- `applyScan`: rename-детекция по inode+size сохраняет прогресс и обложку; пропавшие файлы — `state = 'missing'`, не удаляются. Без изменений.
- Проб: `probeOne` (`probe.ts:57`, ffprobe) для аудио — длительность, кодек, **частота и битность** (сегодня `AudioStreamInfo` в `media/probe.ts:39` их не хранит) + теги через `music-metadata` (артист, релиз, трек, диск, год, обложка). Обложка — `ensureThumb` (`thumbs.ts:147`) → файл в `data/thumbs/`, отдаётся `GET /library/files/:id/thumb` (`routes/library.ts:81`).

### 6.2 Матчинг релиза

- `releaseGroups` (`match.ts:69`): один каталог = один релиз; эвристика «рыхлой» папки завязана на отсутствие `SxxEyy` — заменить на «в папке смешались разные артист/релиз по тегам».
- `findTitle` (`:213`), от сильного к слабому: (1) ID в имени файла/каталога `[deezer=album:302127]` (замена `[tmdbid-N]`/`[imdbid-…]`/NFO); (2) теги → `CatalogProvider.search` с фильтрами `album:`/`artist:`; (3) имя файла/каталога → музыкальный парсер → поиск. Подтверждение: год ±1 и число треков (против `nb_tracks`); `high` → matched, несколько `high` или `medium` → `unsure` + предложение, иначе `unmatched`.
- Результат на строках `media_files`: `releaseId, disc, track, trackTo, matchStatus, matchSuggestion, matchSource, matchGroup` (бывшие `titleId, season, episode, episodeTo`, `schema.ts:1729–1741`); торрент — `torrents.releaseId/matchStatus/matchSuggestion`.
- `planFiles` (`:268`), музыкальная ветка: все аудиофайлы нумеруются `matchAudioFiles` — `01 - Track.flac` уже распознаётся как номер 1 с confidence 0.7 через `bareNumber` (`release-parser/files.ts:98`) при `kind === 'audio'`; `CD1|CD2|Disc n` — в диск (сегодня `seasonFromDirs` знает только `Season`/`S01`); image+cue → виртуальные треки из cue поверх одного файла.
- Неподобранное: `unmatchedGroups` (`:678`) → панель; `setGroupTitle` (`:625`) + `rememberUserAlias` — пользовательские алиасы (`release_aliases.kind='user'`) сохраняются.

### 6.3 Keep и раскладка

- `planVideos` (`linker.ts:103`): музыкальная ветка — все аудиофайлы + cue + обложки (без правила «самый большой файл = фильм»). `placeFile` — лестница hardlink → reflink → copy, без перезаписи; `registerVideo` — adopt-by-inode. Без изменений.
- Раскладка (`library/layout.ts:58–96`): `music/<Артист>/<Релиз> (<Год>)/[CDn/]NN - <Трек>.<ext>`; суффикс каталога `[deezer=album:N]` для повторного распознавания (сегодня `[tmdbid-N]`); image+cue — `<Релиз>.cue` + образ с исходным именем; сборники Various Artists — `music/Various Artists/<Сборник> (<Год>)/` (как Lidarr/Beets; артисты отдельных треков — из тегов); без тегов и вне каталога — `other/<release>/<path>` (`linkOther`, `linker.ts:889`) → раздел «Без тегов».
- Версии: `media_files.version` + лестница суффиксов `[undefined, format, '2'…'5']` в `freeVideoPath` (`:338`) — `format` из парсера вместо `quality`; апгрейды `replacementTorrentId/replacementFileIndex/stale/replaced` + `replaceVersions` (`:612`) — без изменений.
- `downloadOrder` (`torrents/order.ts`) сортирует по сезону/эпизоду → по диску/треку.

### 6.4 Cue-политика MVP

Не резать. Хранится пара «образ + cue»; смещения треков (парсинг `FILE`/`TRACK`/`INDEX 00|01`) — в `media_files.cue` json (`{track, title, offsetMs, durationMs}`); воспроизведение трека — seek по смещению; Range-чтение по образу через движок — та же механика, что чтение Matroska Cues в `media/cueCache.ts` (там «cue» — индекс seek, не cue-лист). Разрезание при Keep — после MVP (решено, §15.5).

### 6.5 Загрузки

- Ручное добавление `POST /torrents` (`routes/torrents.ts:182`) — без изменений. Из Sources: `POST /releases/{id}/open` (бывший `/titles/:id/open`) → `openCandidate` / `downloadTitleImpl` (`sources/download.ts:297`): ранжирование (`sources/rank.ts:592`) → `acquire` (`sources/watch.ts:151`, `.torrent` из индексера) → `linkRelease` → `startDownload` → `ensureSpaceFor` → `downloadFiles` (`torrents/index.ts:1129`, retention `keep`, `selectedFiles`, порядок).
- Guard «не-видео файл → отказ» (`download.ts:319, 460`, `libraryMaintenance/index.ts:2`) → `isAudioFile`.
- Политика хранилища (`storage/{policy,eviction}.ts`: лимит кэша, LRU по `retention='cache'`, защита открытых стримов) — без изменений.

### 6.6 Уведомления Jellyfin/Plex

`libraryNotify` сохраняется: раскладка стандартная, `bindings[].branch` → `music`.

## 7. Воспроизведение

Пайплайн Torsher: `POST /api/playback` (`routes/playback.ts:794`) → библиотечная ветка `playableMediaFile` (`library/folders.ts:581`) или торрент-ветка `prepareStream` (`torrents/index.ts:1422`) → `createSession` (`media/sessions.ts:1048`) → `probeMedia` (`media/probe.ts:645`, ожидание ≤ 4 с) → `pickAudioStream` (`decide.ts:173`) → `decidePlayback` (`:78`) → при необходимости `HlsTranscode`. Ответ `toPlaybackResponse` (`:267`): `streamUrl` = `/api/hls/{id}/main.m3u8` | `/api/library/files/{id}/stream` | `/api/stream/{torrentId}/{fileIndex}`, `externalUrl`, `startPosition`, `media`, `transcode`, `skipSegments`.

### 7.1 Запрос

Тело: `{mediaFileId | torrentId+fileIndex, device, release{id, disc, track}, startPosition}`; для cue-трека — `{mediaFileId, cueTrack}`. В торрент-ветке `streamSelection` (`:727`): keep → весь файл, cache → явный выбор; `addToEngine(…, 'stream', {firstFiles, lowFiles})`: `firstFiles` = текущий и следующий трек (вместо «первых серий»).

### 7.2 Direct или транскодинг

- `decidePlayback` уже терпит `media.video = null`. Правило для музыки: **direct** iff контейнер и кодек ∈ `device.audio` (клиентский профиль `apps/tv/src/lib/deviceProfile.ts:63` уже пробует flac/mp3/opus через `canPlayType`); иначе — **HLS audio-only**. Сегодня HLS видео-only: требуется `media.video` (`sessions.ts:823–840, 889, 939`), `hls.ts:940` всегда мапит видеопоток, аудио — `copy` только для aac/mp3/ac3, иначе AAC 2ch 192k. Нужна ветка `-map 0:a:0` без видео (`copy` для aac/mp3; иначе `-c:a aac -b:a 192k` с сохранением каналов), сегменты 6 с (`hls.ts:24`).
- Транскодинг (ffmpeg, `-c:a`): APE, WavPack, DSD (`dsf/dff`), ALAC при отсутствии поддержки клиента.
- **Критично:** `untrustedInputArgs` (`media/inputSafety.ts:47`) ставит `-format_whitelist` с видео-демуксерами (`:6–18`) — `flac`, `mp3`, `wav`, `ape`, `wv`, `dsf` надо добавить, иначе ffmpeg откажет до декодирования. `Container` enum (`probe.ts:5`) — добавить аудио-контейнеры; `contentTypeOf` (`torrents/media.ts:30`) — MIME (`audio/flac`, `audio/mpeg`, `audio/ogg`, `audio/mp4`, `audio/x-wav`, `audio/x-ape`, `audio/x-dsf`…), сегодня отдаёт `application/octet-stream`.

### 7.3 Стрим

Go-движок формат-agnostic (подтверждено: единственное упоминание видео — комментарий в `window.go:43`): `openStream` (`engine/client.ts:721`) проксирует Range/206/416 и заголовки, `SetResponsive()` + 16 MiB readahead, High priority кускам в окне `?window=N` (`engine/window.go`). Окно `streamWindowOf` (`torrents/playback.ts:243`, 180 с битрейта, 64–1024 MiB) для треков избыточно, но безвредно: трек скачивается целиком. Библиотечный файл — `sendLibraryFile` (`library/stream.ts:34`). Без изменений.

### 7.4 Позиции и «Продолжить слушать»

`PUT /api/watch-state` (`playback.ts:2094`) → `saveTitleProgress` (`sources/progress.ts:158`) → `track_progress` (PK профиль + `releaseId` + `disc` + `track`); торрент и файл — только «последний источник», при смене релиза строка сохраняется. **Пороги Torsher неприменимы:** `isWatched` (`torrents/playback.ts:204`) считает просмотренным всё короче 300 с сразу после старта — то есть каждый трек; `resumePosition` (`:224`) возвращает null при < 5 %. Заменяются правилом §7.5.

### 7.5 Правило завершения

Трек прослушан (запись дневника + отметка), если позиция ≥ 95 % длительности, либо ≥ 30 с и до конца < 5 %; seek в конец не считается (позиция после `seek` не учитывается до возобновления естественного продвижения); длительность < 30 с — по факту конца. Для cue-треков — то же по смещению внутри трека. Возобновление: < 5 % → с начала; ≥ 95 % → следующий трек. Порог подтверждён владельцем 2026-12-30 (§15.4).

### 7.6 Очередь и следующий трек

Сегодня гибрид: сервер `GET /titles/:id/up-next` (`routes/titles.ts:582`, только TV) → `nextEpisodeFor` (`sources/resume.ts:169`) + `episodeFileIn` (`:120`, файл в том же торренте); клиент `PlayerPage.vue:762–780` выбирает файл того же торрента → библиотеку → sources; `playNext` (`:1493`) сохраняет позицию и делает `router.replace(automaticEpisodeRoute)` → новый `POST /playback`, инстанс плеера живёт и меняет `src`. Для музыки: `GET /releases/{id}/up-next` → `{disc, track, mediaFileId | torrentId+fileIndex}` в пределах релиза, для всех платформ; клиент — та же цепочка; после последнего трека релиза — стоп. Переключение версии без остановки — как сегодня.

### 7.7 Тексты

Поверхность субтитров сохраняется: `/playback/:id/subtitles/*` → `/playback/:id/lyrics/*`; WebVTT-тайминг ≈ LRC; смещения `subtitle_offsets` → `lyrics_offsets`; очередь `subtitle_jobs` + провайдер-абстракция → `lyrics_jobs` + LRCLIB и embedded-тексты. `findSidecars` (`media/subtitles.ts:111`) — образец для связки `.cue` ↔ образ и `covers/`. Из плеера уходят intro/credits skip-segments (`services/segments`), выбор дорожки по студии озвучки, HDR/bit-depth, `rememberVideoSize`.

### 7.8 Готовность к gapless

MVP без gapless, но плеер проектируется так, чтобы добавить его без переделки: один непрерывный аудио-контекст на релиз, предзагрузка следующего трека (`firstFiles` уже включает его), позиции треков известны заранее.


## 8. «Моё» и домохозяйство

- **Дневник прослушиваний**: автозаписи по §7.5 + ручные (дата, заметка, «переслушивание»); обзор по месяцам (число прослушиваний, активные дни, интересы по жанрам/артистам).
- «Послушать позже», «Избранное», «Брошенное», оценки 1–10 на **релизе**; «любимый трек» — избранное на треке (в списках — трек с обложкой релиза).
- «Что послушать» (до 12 кандидатов): похожие артисты и чарты жанров, объяснение «почему» по реальным сигналам (оценка, избранное, дневник).
- «Для двоих»: совпавшие «Послушать позже» двух профилей; PIN-правила как в Torsher.
- «Слушать вместе»: комната хост + 3, тот же механизм (`watchTogether`), файл из библиотеки.
- Коллекции: общие для домохозяйства, элементы — релизы и артисты; на доме ряд; управление в панели.
- Гости: витрина, «Послушать позже», запрос релизов владельцу.
- Explicit: возрастное ограничение профиля скрывает/помечает explicit-треки и обложки; правило действует и на поиск, и на очередь.

## 9. Витрина (web) и панель

### 9.1 Витрина

Страницы: **Home** (`mode: all|albums|artists|library` вместо `all/movies/series/library`; свои ряды → каталог: топ-треки, топ-альбомы, топ-артисты, чарты по жанрам, подборки редакторов), **Catalog** (жанр → вкладки артисты/релизы/треки/подборки; чарты), **Search**, **Artist** (фото, топ-треки, дискография по типам, похожие; бывшие `PersonPage` + сериальная часть `TitlePage`), **Release** (обложка, лейбл/дата/жанр, треклист по дискам, версии, действия; бывший `TitlePage`, 3,1 тыс. строк — самый тяжёлый rewrite), **Sources** (фильтры формат/источник/битность/диски; сортировки), **Files** (треки релиза внутри торрента, cue-треки, полнота против каталога), **Player** (OSD, очередь треков, тексты, выбор версии; `PlayerEpisodes`/`PlayerUpNext` → очередь), **Mine** (продолжить, послушать позже, избранное, брошенное, оценки, дневник, обзор, что послушать, для двоих, коллекции, прослушанное), **Collections**, **Profiles/PIN**, **Listen Together**, **Settings** (устройство, спидтест, about), **Connect/Pairing/Guest\***. Удаляются: `HomeVideoPage`+`AlbumCard` («домашнее видео» — аналог не нужен, раздел «без тегов» живёт в Library), `FollowPanel`, `ScheduleCard`, `NewEpisodeCard`, `ResolvePage` (трек-резолюция переезжает в Files/Player).

Квадратные обложки: вводится токен `--cover-ratio: 1` и `--cover-width` (сегодня отношения в токенах нет, 2:3 захардкожен в `PosterCard.vue:132`, `PosterSkeleton.vue:28`, `AllCard.vue:77` как `padding-top: 150%` и явной высотой в `PersonPage.vue:449`; `--poster-width: 240u` задаёт высоты рядов через `useRowFit/lib/rowFit`). `HeroPanel` — обложка + название вместо backdrop + logo 760×200; `BackdropLayer` остаётся (на вход — размытая обложка/фото артиста); `PlayerStage/PlayerPauseScreen` — квадратная обложка; `AppScreensaver` — лента обложек. Перечня размеров в клиенте нет: сервер резолвит каждый арт-URL сам, поэтому достаточно полей `cover`/`photo` с нужным размером.

Touch-вёрстка (веб-MVP): крупные цели нажатия, горизонтальные свайпы для рядов, нижняя навигация на телефоне, плеер как мини-бар; пультовая навигация (focus-движок) сохраняется и работает в браузере на ТВ.

Демо-режим сохраняется как механизм: monkeypatch `window.fetch` (`apps/tv/src/demo/index.ts` → `packages/demo/src/router.ts`, типизированные роуты `method + path`), включается `vite build --mode demo` (`__DEMO__`), чанк выпадает из обычной сборки. Данные — синтетический каталог музыки вместо 28 фильмов: ≈40 артистов, ≈120 релизов, ≈1 000 треков; `art.ts` рисует SVG-обложки 1:1 (сегодня 2:3 и 16:9). `coverage.ts` + `router.test.ts` требуют мок на каждый вызов `api.x.y(` — обязательный тест Magnitola (§14). Мок типизирован сгенерированными DTO, поэтому изменение DTO ломает typecheck демо — желаемая синхронизация.

### 9.2 Панель

Страницы — 13-строчные обёртки над `*View`; логика в `components/*`. Остаются без изменений: `ui/`, `settings/` (backups, network, storage, torrent-engine `Torrent*Card`), `people/` (профили, устройства, гости, PIN), `notifications/`, `overview/`, `logs/`, `wizard/`, `shell/`, `updates/`, `auth/`. Adapted: `downloads/` и `sources/` (механика та же, метки и имена файлов для музыки), `library/` (`FixMatchDialog` → подбор релиза/артиста), `collections/` (элементы-релизы/артисты), `settings/metadata.vue` + `MetadataKeyCard` → «Источник каталога»: статус Deezer, TTL-множитель, «слить кэш» (заменяет TMDB-ключ), карточки субтитров → «Тексты» (LRCLIB), `LibraryNotify*` остаётся. Удаляются: `follow/` (4,7 тыс.), `useFollow*`, `useTitleCleanup`, `history/`, `settings/follow.vue`, `FollowDefaultsCard/FollowAudioCard/FollowNumberCard`, `ImdbDatasetCard`, `ExternalLists*`, `TitleSearch/TitlePreviewDialog` (→ `ReleaseSearch/ArtistSearch`), импорт профилей, `maintenance/` (вместе с Follow).


## 10. API и клиенты

- OpenAPI → `packages/api-client`: сегодня 41 модуль и 375 методов (`api.catalog.*`, `api.titles.*`, `api.mine.*`, `api.playback.*`…), DTO — `*Input`-интерфейсы; `createApiClient` (same-origin по умолчанию, cookie, single-flight refresh при 401, retry GET/HEAD на 408/429/5xx, 10 с, режимы ошибок `global|toast|silent`, заголовки корреляции) — framework-agnostic и не меняется. Процесс `pnpm generate:api` и закоммиченный `generated/index.ts` сохраняются.
- Убираются плагины маршрутов (`routes/api.ts`): `follow`, `arrTransfer`, `simkl`, `externalLists`, `httpAddons`, `addonViewer`, `jellyfin`, `jellyfinImport`, `profileImports`, `libraryMaintenance`, `titleCleanup`, `subtitleSettings`, `subtitleJobs`; соответствующие модули клиента исчезают из генерации.
- Переименовываются: `/titles/*` → `/releases/*`, `/persons/*` → `/artists/*`, `episodes` → `tracks`, `/catalog/discover` → `/catalog/genre/{id}/{kind}`, `/catalog/backdrops` (скринсейвер) — остаётся с обложками.
- Добавляются: `/catalog/genres`, `/catalog/charts`, `/catalog/editorial`, `/artists/{id}/{releases,top,related}`, `/releases/{id}/tracks`, `/lyrics/{trackId}` (поиск + get), cue-метаданные (`tracks[]` с `offset/duration`) в ответах файлов, `/settings/catalog` (статус, TTL, drain).
- Изображения: `/img/{size}/{ref}` с размерами 250/500/1000; `ref` — md5 картинки Deezer; `Cache-Control` по §4.4; маршрут остаётся `hide: true` в OpenAPI.
- Диагностика `app.ts:49-62` перечисляет operationIds для метрик — обновить список.

## 11. Удаления и переименования

**Удаляются в MVP** (восстановление — из истории upstream по мере возврата функций):

- Сервер: `services/{follow,transfer,simkl,externalLists,addons,titleCleanup,jellyfin,libraryMaintenance,ratings/imdb}`, `services/tmdb/{episodeGroups,recommendations,certification,tracker}.ts`, `services/subtitles/{addons,target}.ts`, `services/media/subtitles.ts` (→ `services/lyrics/`), `routes/{follow,arrTransfer,transfer,simkl,externalLists,httpAddons,addonViewer,jellyfin,jellyfinImport,profileImports,libraryMaintenance,titleCleanup,subtitleSettings}.ts`, таблицы из списка «Удалить» в §3.3.
- Витрина: `HomeVideoPage`, `AlbumCard`, `FollowPanel`, `FollowBadge`, `ScheduleCard`, `MineSchedule`, `NewEpisodeCard`, `ResolvePage`, `resolveEpisode`, `useEpisodeActions`, `useTitleFollow`, `useFollowSave`, `useFollowVoices`, `useTitleFollowSync`, `titleActions.ts` (→ `releaseActions.ts`), `useInitialSeason`; `Episode*` → `Track*`; `useSubtitles`/`PlayerSubtitleSearch` → `useLyrics`/`PlayerLyricsSearch`.
- Панель: `components/follow/`, `history/`, `maintenance/`, `TitleSearch`, `TitlePreviewDialog`, `ImdbDatasetCard`, `ExternalLists*`, `FollowDefaultsCard/FollowAudioCard/FollowNumberCard`, `settings/follow.vue`, `pages/follow/*`, `pages/downloads/cleanup.vue`, демо-хендлеры follow/import/maintenance.
- Пакеты: `packages/demo/src/{titles,studios}.ts` (→ музыкальные), `packages/i18n/src/follow.ts`, пространства ключей `follow.*` (150), `panel.follow.*`, `panel.imports.*`, `subtitleLanguages.*` (→ `lyrics*`), `countries.*` (в каталоге музыки стран нет).

**Переименования** (механические, в доменных и adapted-модулях; в pristine-модулях — только там, где тип ссылается на домен):

| Было | Станет | Где |
| --- | --- | --- |
| `titleId`, `parseCatalogId`, `toCatalogId` | `releaseId`, `parseReleaseId`, `toReleaseId` | 31 таблица, 40 файлов |
| `season`, `episode`, `episodeTo` | `disc`, `track`, `trackTo` | 15 таблиц с NOT NULL, DTO, клиент |
| `Title`, `TitleDetails`, `Episode`, `Person`, `Card` | `Release`, `ReleaseDetails`, `Track`, `Artist`, `ReleaseCard`/`ArtistCard`/`TrackCard` | DTO, api-client, витрина, демо |
| `watch`/`watched`/`rewatch` в доменном смысле | `listen`/`listened`/`replay` | `diary_entries.origin`, `viewing_*` → `listening_*`, `rewatch_cycles` → `replay_cycles` |
| `subtitle` | `lyrics` | `subtitle_offsets` → `lyrics_offsets`, настройки, компоненты |
| `voiceStudio/voiceType`, `title_voices`, `studios` | — (удалить) | schema, parser, UI |
| `certification`, `titleAge`, `cachedTitleAge` | `explicit`, `explicitGate` | `profiles/access.ts`, `mine/*`, DTO |
| `TMDB_*`, `TmdbError`, `tmdbGet` | `CATALOG_*`, `CatalogError`, провайдер | config, routes, net/check |
| `--poster-width`, `padding-top: 150%` | `--cover-width`, `--cover-ratio` | tokens, PosterCard/PosterSkeleton/AllCard, rowFit |

Не переименовываются в MVP (pristine-модули, чтобы не плодить расхождения с upstream; отдельный коммит позже): заголовок `X-Torsher-Request-Id`, ключи `localStorage['torsher.panel.language']`, scope пакетов `@torsher/*`, имя бинарника `torsher-engine`, env `TORSHER_SKIP_PRE_UPDATE_BACKUP`. Решение 2026-12-30 (§15.9): переименовать одним механическим коммитом после первого релиза.

## 12. CI, релиз, Docker

- `ci.yml` (push в `main`, PR; job `changes` фильтрует engine/android) — остаётся; шаги Android-обложки за флагом до возврата ТВ.
- `release.yml` (тег `v*.*.*`, `workflow_dispatch`): имена образов `ghcr.io/torsher-app/torsher` → `ghcr.io/vanadium23/magnitola`; шаги Android APK (keystore-секреты) и webOS — `if:` за флагом `vars.TV_SHELLS == 'true'`; публикация релиза GitHub — остаётся.
- `deploy-site.yml` (SSH-секреты), `docker-hub.yml` (`vars.DOCKERHUB_IMAGE != ''`), `pulls-badge.yml` (`github.repository == 'torsher-app/torsher'`) — в форке не срабатывают; удалить `pulls-badge.yml`, остальные оставить до появления своего сайта и Docker Hub.
- `Dockerfile`: убрать стадию `tmdb-app-key` и secret `tmdb_app_key`; переменную `TMDB_ACCESS_TOKEN` — из документации; бинарник движка `torsher-engine` — не переименовывается до первого релиза (§15.9).
- `bumpy.json`: без изменений, кроме `include` ТВ-обложек при их отключении из релиза.
- README, `apps/site` (VitePress, EN): переписать под Magnitola — Quick start, «Magnitola и альтернативы» (Navidrome, Jellyfin + Finamp, Plexamp, Lidarr, Soulseek, Beets, Roon, Lyrion), страница «Источник каталога: Deezer» с условиями (без превью, без LLM, некоммерческое), Legal с атрибуцией Torsher (AGPL) и Deezer.
- `THIRD_PARTY_LICENSES`: добавить `music-metadata`, LRCLIB — в документацию, не в код.

## 13. Нефункциональные требования

- Один контейнер, x86-64/arm64, SQLite, Node 24, Go 1.24, ffmpeg/ffprobe — как Torsher.
- Без телеметрии; единственный внешний запрос от имени проекта — проверка обновлений (GitHub releases этого репозитория).
- Лицензия AGPL-3.0 с атрибуцией Torsher; условия Deezer — §4.4 (без превью, без LLM); LRCLIB — открытый API, атрибуция на About.
- Безопасность: ввод имён файлов/релизов проходит `inputSafety`; cue-парсер — только чтение; никакой записи в read-only папки.
- Производительность: витрина в браузере отвечает на пульт/клавиатуру без фокуса-«прыжков»; стартовый экран дома — ≤ 3 запросов к каталогу при тёплом кэше.

## 14. Критерии проверки (что обязаны доказать тесты плана)

1. Парсер: корпус `music-*.json` проходит снимки (`toMatchFileSnapshot`, jsonl), пороги: ≥ 150 случаев (решение 2026-12-30), ≥ 90% по каждому целевому полю; `pnpm accuracy` печатает статистику.
2. Мэтчер: файлы, cue, диски, теги → треки релиза; полнота против каталога; версии.
3. Провайдер: fixture-ответов Deezer (реальные дампы `/chart`, `/artist`, `/album`, `/search`) → доменные DTO; TTL по видам; `stale` при недоступности; «слить кэш»; ключи `deezer:…:v{N}`.
4. Ранжирование: порядок на корпусе кандидатов (формат → источник → полнота → сиды).
5. Библиотека: скан read-only папки, Keep хард-линком, раскладка, обложка из тегов, «нужно подобрать релиз».
6. Плеер: позиция на (профиль, релиз, трек), общий для версий; правило завершения §7.5; тексты synced/plain и смещение; очередь треков.
7. Домохозяйство: дневник, списки, оценки, коллекции, «Для двоих», explicit-ограничение, «Слушать вместе».
8. Панель: мастер, источник каталога, сеть, библиотека, загрузки, уведомления, бэкапы.
9. Демо: `packages/demo` покрывает каждый `api.x.y(` витрины (`coverage.ts` + `router.test.ts`), демо-сборка витрины и панели работает без сервера.
10. i18n: парность ключей трёх локалей и псевдо-локаль (`locales.test.ts`, `pseudo.test.ts`) проходят после переработки пространств.
11. Миграции: структурный тест журнала для единственной начальной миграции; `migrateDb()` дважды на пустой базе идемпотентен; `standData.test.ts` — имена таблиц и ключи настроек Magnitola.
12. `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`, `pnpm generate:api` без диффа, сборка Docker-образа без стадии `tmdb-app-key`.

## 15. Флаги владельцу (все сняты 2026-12-30)

1. ~~**Переименование `title`→`release`, `episode`→`track`, `person`→`artist`** во всех доменных модулях и в adapted-классе.~~ — **решено 2026-12-30: переименовать везде** (API, БД, DTO, витрина, панель); расхождение с upstream — только в adapted/rewritten-модулях, где оно неизбежно.
2. ~~Кэш каталога — нормализованные таблицы~~ — **снято инвентаризацией БД:** Torsher хранит каталог как ключи + блобы `meta_cache` без FK на сущности; Magnitola сохраняет этот паттерн (§3.3) — дешевле, проверено, дружит с Discogs после MVP через `release_external_ids`.
3. ~~**Каталог без discover-фильтров** (§4.3): согласен ли владелец с жанровыми страницами вместо сетки с фильтрами года/рейтинга в MVP?~~ — **решено 2026-12-30: принять** — жанровые страницы с вкладками + чарты + подборки редакторов; фильтры года/типа — внутри полученной страницы; второй источник ради фильтров в MVP не добавляется.
4. ~~**Порог прослушивания** 95% / < 30 с (§7.5) — подтвердить.~~ — **решено 2026-12-30: подтверждено** (95 %, либо ≥ 30 с и < 5 % до конца); семантика ListenBrainz (≥ 50 % или ≥ 240 с) не принимается — наша запись и так проходит их порог при будущем синке.
5. ~~**image+.cue не резать в MVP** (§6.4), резать при Keep после MVP — подтвердить.~~ — **решено 2026-12-30: не резать в MVP**; резать при Keep — после MVP.
6. ~~**Код Jellyfin-слоя, maintenance, titleCleanup** завязан на title/episode: удалить в MVP или держать выключенным?~~ — **решено 2026-12-30: удалить в MVP**, восстановление из истории upstream, когда вернутся их функции (Jellyfin — после MVP, maintenance — вместе с Follow).
7. ~~**Оценки**: на релизе 1–10, «любимый трек» — избранным; оценки на треке — нет.~~ — **решено 2026-12-30: подтверждено** — оценка на релизе, «любимый трек» флагом избранного (`profile_tracks`), числовых оценок на треках нет.
8. ~~**Демо-режим**: синтетический каталог с генерируемыми квадратными обложками вместо фильмов — подтвердить объём (≈40 артистов, ≈120 релизов).~~ — **решено 2026-12-30: подтверждено** — ≈40 артистов, ≈120 релизов, ≈1 000 треков; данные генерируются скриптом.
9. ~~**Брендинг-идентификаторы** в pristine-модулях (`X-Torsher-Request-Id`, `torsher.panel.language`, `@torsher/*`, `torsher-engine`): после первого релиза — или сразу?~~ — **решено 2026-12-30: после первого релиза** одним механическим коммитом; в MVP pristine-модули не трогаем ради мержей с upstream.
10. ~~**`disc`/`track` NOT NULL**: `disc` NOT NULL DEFAULT 1, `track` NOT NULL в `track_progress`/`listening_attempts`; в `diary_entries.track` — nullable только для ручных записей «прослушал весь релиз» (аналог «сериал без эпизодов» в Torsher). Подтвердить.~~ — **решено 2026-12-30: подтверждено.**
11. ~~**«Домашнее видео»** (`HomeVideoPage`, `libraries.kind = home`) — удалить без аналога?~~ — **решено 2026-12-30: удалить без аналога**; файлы без тегов покрывает раздел «Без тегов» в библиотеке.
