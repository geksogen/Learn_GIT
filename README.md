# Learn_GIT — документация как код (docs-as-code)

Учебный репозиторий. Демонстрирует, что документацию
можно вести так же, как код: в Markdown, рядом с описанием API, с диаграммами,
записанными кодом, и с автоматической проверкой и публикацией через CI/CD.

Портал документации: https://geksogen.github.io/Learn_GIT/

## Идея подхода

1. Документация живёт в git-репозитории — обычные файлы, как у программистов.
2. Изменения проходят через ветки и pull request — историю видно, ошибку можно откатить.
3. Перед публикацией документацию проверяют автоматические линтеры.
4. Сайт собирается и публикуется (GitHub Actions), руками никто ничего не выкладывает.

## Структура репозитория

| Путь | Что там |
|---|---|
| `docs/` | Markdown-страницы портала: архитектура IoT через MQTT (PlantUML C4 + Mermaid sequence), страницы API |
| `service_a_swager/`, `service_b_swager/` | OpenAPI (Swagger) контракты сервисов, встраиваются в страницы через `<swagger-ui>` |
| `mkdocs.yml` | Сайт: тема Material, меню, плагины (Mermaid, PlantUML, Swagger UI) |
| `requirements.txt` | Зависимости сборки |
| `.spectral.yml` | Правила линтинга OpenAPI (набор `spectral:oas`) |
| `.vale.ini`, `.vale/styles/` | Настройка текстового линтера Vale и кастомный стиль `Learn_GIT` |
| `.github/workflows/Mkdocs.yml` | Сам пайплайн CI/CD |

## Этапы пайплайна

```
правка в ветке ──> pull request ──> merge в master ──> публикация на GitHub Pages
                    │
                    ├─ 1. Spectral: линтинг OpenAPI-спецификаций
                    ├─ 2. Vale: линтинг текста документации (Markdown)
                    ├─ 3. mkdocs build --strict: сборка с проверкой
                    │     битых ссылок, несуществующих пунктов меню
                    └─ 4. preview-артефакт: собранный сайт (zip) можно
                          скачать и посмотреть до мержа
```

1. **Pull request обязателен** — в `master` нельзя пушить напрямую (защита ветки).
2. **Линтинг контрактов** — [Spectral](https://github.com/stoplightio/spectral) проверяет OpenAPI:
   каждый запрос/ответ описан, ссылки `$ref` существуют, есть `responses`.
   Ошибка линтера — красный чек, мержить нельзя.
3. **Линтинг текста** — [Vale](https://vale.sh) проверяет сам Markdown: повторяющиеся
   слова («<!-- vale off -->здесь здесь<!-- vale on -->»), опечатки в терминах
   (`<!-- vale off -->swager<!-- vale on -->` вместо `swagger`).
   Готовые английские стили для русского текста бесполезны, поэтому стиль
   `Learn_GIT` написан руками (`.vale/styles/Learn_GIT/`). На PR ошибки
   видны как аннотации прямо у строк вкладки Files changed.
4. **Строгая сборка сайта** — `mkdocs build --strict`: любая битая внутренняя
   ссылка или пункт меню, ведущий в никуда, роняют сборку.
5. **Preview на PR** — job собирает сайт в артефакт: Checks → job
   `Build docs preview` → Summary → Artifacts. Скачал zip — открыл `index.html`
   — увидел, что получится после мержа, не публикуя ничего в интернете.
6. **Деплой** — после merge в `master` job `deploy` пересобирает сайт и
   публикует на GitHub Pages.

## Что ловит пайплайн (живые примеры)

В репозитории сохранены учебные ветки с намеренными ошибками:

- `demo/broken-openapi` — у операции `POST /clients` удалён блок `responses`
  → Spectral: `"post" property must have required property "responses"`
- `demo/protected-master` — опечатка в `$ref` (`Client` → `Clint`)
  → Spectral: `'#/components/schemas/Clint' does not exist`

На обоих PR видно: чек `Lint OpenAPI specs (Spectral)` красный, кнопка
Merge заблокирована защитой ветки.

Для Vale такой демо-цикл прямо в истории коммитов этого README: коммит с
файлом «<!-- vale off -->здесь здесь<!-- vale on -->» и «<!-- vale off -->swager<!-- vale on -->»
сделал чек `Lint prose (Vale)` красным,
следующий коммит вернул его в зелёное состояние.

## Попробовать локально

```bash
pip install -r requirements.txt
mkdocs serve        # сайт на http://127.0.0.1:8000
mkdocs build --strict   # сборка с проверками, как в CI
npx @stoplight/spectral-cli lint service_a_swager/service_a.yml service_b_swager/service_b_api.yml
# Vale — отдельная утилита, скачать бинарник: https://vale.sh
vale docs README.md # проверка текста, конфиг .vale.ini подхватывается сам
```
