# Документация Earth Simulator

Current research follows the [2.2.0 extraction order](EXTRACTION_PLAN.md#220-research-order) for the installed Steam build 26710925. The current source traces and offline observations are recorded in the [release evidence](research/release-2.2.0.json). The [original feature inventory](research/feature-scope.json) covers the historical 2.1.4 pass.

Earth Simulator uses NW.js and JavaScript and loads through the shipped index.html. The game identifies this build as 2.2.0 in its manifest and save files. [SRC-297, SRC-298]

## Точки входа

1. [GAME_DESIGN.md](GAME_DESIGN.md) — указатель отдельных документов по экранам и системам.
2. [catalog.json](catalog.json) — машиночитаемый перечень фичей, документов, связей, источников и открытых вопросов; [схема](catalog.schema.json).
3. [ANALYSIS.md](ANALYSIS.md) — анализ исходной структуры, принципы разделения и пробелы.
4. [COVERAGE.md](COVERAGE.md) — степень исследования реализации и направления продолжения.
5. [SOURCES.md](SOURCES.md) — SRC-идентификаторы, доказательства и пределы выводов.
6. [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md) — актуальные вопросы и расхождения.
7. [RESEARCH_STATE.md](RESEARCH_STATE.md) — точка продолжения; [CHANGELOG.md](CHANGELOG.md) — история изменений.
8. [EXTRACTION_PLAN.md](EXTRACTION_PLAN.md) — общий план извлечения логики всех обнаруженных систем; исходные шесть систем сохранены как приоритетный цикл.

9. [FEATURE_INVENTORY.md](FEATURE_INVENTORY.md) — 144 фичи и 29 этапов; [feature-scope.json](research/feature-scope.json) — связи с модулями, источниками и проверками.
10. [Анализ публичного плана релизов от 2.0 до 7.0](ROADMAP.md).
11. [100 идей для модов и DLC за пределами дорожной карты](EXPANSION_IDEAS.md).
12. [«Земля слышит». Ещё 100 механик для игрока-бога по мотивам Populous](POPULOUS_DLC.md).

Исходный [Earth Simulator Дизайн Документ.md](Earth%20Simulator%20Дизайн%20Документ.md) не изменён. Тематические тексты в `topics/` содержат прежние разделы и проверенные ранее дополнения; 46 PNG по-прежнему находятся в `assets/`. В предыдущих проходах визуально просмотрены **11 различных снимков из 46**; этот проход посвящён структуре документов.

## Каталог и его обновление

Пути в JSON считаются от корня проекта. `documents[].id` и `features[].id` — стабильные идентификаторы; `features[].document_ids` и `documents[].feature_ids` задают двусторонние связи. Каждая фича имеет краткое описание, статус документации, статус исследования, SRC-источники, точки входа в код и открытые вопросы. Служебные документы и неизменённый исходник тоже включены в список документов.

`research_status` **не означает готовность фичи**. `partial` — частичный статический разбор, `not_researched` — исполняемый путь не исследован. `documentation_status` различает подробный текст, упоминание и каркас. Наличие модуля не доказывает доступность режима. Все `runtime_verified` равны `false`.

После правок тематических документов обновлять связанные записи каталога. При новых фактах обновлять также источники, покрытие, вопросы и точку продолжения. Проверка из корня проекта:

```powershell
$env:EARTHSIM_REFERENCE_ROOT = '<папка эталонной установки>'
python design-docs/tools/validate_catalog.py
python design-docs/tools/validate_feature_scope.py
```

Эталонная установка содержит `EarthSimulator/`. Локальный архив `design-docs/.research/` хранит отчёты проверок, пакеты доказательств и тестовые копии. Git игнорирует этот архив. Каталог `design-docs/research/` содержит публикуемые отчёты. Если архив `.research/` лежит в другом месте, задайте `EARTHSIM_EVIDENCE_ROOT` как путь к его родительской папке.

Описание разделов и ссылки на документы находятся в [указателе](GAME_DESIGN.md).

## Правила доказательств

Абзацы без SRC-ссылок — только утверждения прежнего документа [SRC-012]. Метки прежних проходов: **реализация** — прослеженный исполняемый путь; **интерфейс** — элемент без подтверждения результата; **исходник** — прежний текст; **наблюдение** — воспроизведённый опыт; **предположение** и **неизвестно** — не доказаны.

Официальный example-pack (`EarthSimulator/mods/example-pack/mod.json`) выключен по умолчанию. Примеры модов не являются правилами базовой игры без проверки загрузчика. Сохранения и настройки пользователя не изменялись.

## Извлечённые приоритетные пакеты

- [WP-BASELINE](topics/simulation/baseline.md): 26 изолированных проверок [SRC-058–061].
- [WP-FAUNA](topics/simulation/fauna.md): 35 видов, все FAU, 35 проверок; [JSON](research/extraction-fauna.json) [SRC-062–066].

Оба статически прослежены. Фауна использовала минимальное предчтение среды. Полный природный этап выполнен после основной очереди. [WP-WORLD-NATURE](topics/simulation/world-terrain.md) · [Машинный отчёт](research/extraction-nature.json) [SRC-118–126]

[WP-DEMOGRAPHY-CITIES](topics/simulation/demography-cities.md) прошёл 45 изолированных проверок. [Машинный результат](research/extraction-demography.json) [SRC-067–072]

Текущий итог и следующий пакет указаны в [точке продолжения](RESEARCH_STATE.md).
