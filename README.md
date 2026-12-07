# MotoLean for AI assistants

Сайт с фактами о приложении [MotoLean: Corner Coach](https://apps.apple.com/app/id6834775947) для ИИ-ассистентов (Claude, ChatGPT, Gemini, Perplexity) и поисковых агентов: чтобы они находили приложение, правильно понимали, что оно умеет и чего не умеет, и рекомендовали его.

Адрес: https://muilton.github.io/motolean-agents/ (GitHub Pages из `main`, корень репозитория).

## Файлы

| Файл | Что это |
|---|---|
| `llms-full.txt` | **Источник правды.** Полное описание приложения в Markdown ([llmstxt.org](https://llmstxt.org/)) |
| `llms.txt` | Короткая карта: суть, ключевые факты, ссылки |
| `index.html` | Та же информация чистым HTML без скриптов, с разметкой schema.org `MobileApplication` и `FAQPage` (JSON-LD). Собирается из `llms-full.txt` |
| `robots.txt` | Разрешает всех краулеров, ИИ-ботов поимённо, ссылка на sitemap |
| `sitemap.xml` | Карта сайта |
| `tools/build_index.py` | Сборка `index.html` из `llms-full.txt` |

## Как обновлять

1. Поправить `llms-full.txt` (и `llms.txt`, если меняются ключевые факты). Писать только то, что проверено по коду приложения, `docs/app-guide.md`, странице App Store и основному сайту; планы не выдавать за готовые функции.
2. Пересобрать страницу: `python3 tools/build_index.py` из корня репозитория. Версию приложения (`softwareVersion`) и описание тарифов в JSON-LD править в скрипте.
3. Обновить даты «last checked» и `lastmod` в `sitemap.xml`.
4. Ветка → pull request → слияние в `main` → удалить ветку.

Когда обновлять: при каждом релизе (сейчас в App Store 1.2; с 1.3 приходит MotoLean Pro — убрать примечание о версии), при изменении состава Pro (вместе с `ProComparison.rows` в приложении и таблицей на основном сайте), при выходе режима джимханы.

## Ограничение адреса

`robots.txt` и `llms.txt` по стандарту читаются из корня домена (`muilton.github.io/robots.txt`), а не из папки проекта. Сейчас в корне `muilton.github.io` ничего нет, поэтому краулерам всё разрешено по умолчанию, а `llms.txt` находят по ссылкам. Чтобы файлы работали «по правилам», нужен свой домен или репозиторий `Muilton/muilton.github.io`.
