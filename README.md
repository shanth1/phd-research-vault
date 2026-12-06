# Distributed Computing in Heterogeneous Opportunistic Networks (PhD Vault)

Исследовательская база знаний для диссертации. Чистый Markdown, без сторонних плагинов Obsidian. Управление и разбор материалов автоматизированы через LLM-агентов (`.AGENTS.md`).

## Файловая структура
* `00-inbox/` — буферная зона. Сюда закидываются сырые ссылки, PDF-тексты, заметки и мусор для разбора агентом.
* `01-clusters/` — главные узлы-хабы. Сами файлы пустые, служат точками притяжения (на них ссылаются файлы из `02-sources` и `03-thoughts`).
* `02-sources/` — литература и источники (статьи, книги, репозитории, видео).
* `03-thoughts/` — мои мысли, гипотезы, архитектура, критика, атомарные концепты.
* `04-templates/` — шаблоны для агента и ручного создания.
* `05-docs/` — документация для человека (`guide.md`).
* `.AGENTS.md` — системная инструкция и таксономия тегов для ИИ-агентов.

## Система иерархических тегов
Все теги прописываются в YAML-свойстве `tags:` (без символа `#` внутри YAML, Obsidian рендерит их нативно).

1. **Тип узла (`node/*`)** — разделяет сущности на графе и в поиске:
   * `#node/cluster` — хабы в `01-clusters/`
   * `#node/source` — источники в `02-sources/`
   * `#node/thought` — мои мысли и концепты в `03-thoughts/`
2. **Статус (`status/*`)**:
   * `#status/unread` | `#status/reading` | `#status/reviewed` | `#status/implemented` | `#status/dropped`
3. **Тип источника (`type/*`)**:
   * `#type/paper` | `#type/book` | `#type/thesis` | `#type/repo` | `#type/video` | `#type/spec` | `#type/article`
4. **Рейтинг качества (`tier/*`)**:
   * `#tier/s` | `#tier/a` | `#tier/b` | `#tier/c` | `#tier/unrated`
5. **Происхождение (`origin/*`)**:
   * `#origin/ru` (отечественные) | `#origin/intl` (зарубежные)

*(В будущем добавится `#chapter/1`, `#chapter/2` и т.д. под главы диссертации).*

## Как фильтровать (Нативный поиск Obsidian)
* Все непрочитанные научные статьи:
  `tag:#node/source tag:#type/paper tag:#status/unread`
* Топовые статьи (S-tier), которые еще не внедрены:
  `tag:#node/source tag:#tier/s -tag:#status/implemented`
* Все мои мысли, связанные с платформой:
  `tag:#node/thought [[platform]]`
* Все источники по оппортунистическим сетям:
  `tag:#node/source [[opportunistic-networks]]`
* Все отечественные статьи для баланса списка литературы ВАК:
  `tag:#node/source tag:#origin/ru`
