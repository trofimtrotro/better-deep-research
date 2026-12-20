# better-deep-research

Скилл для OpenCode (и других Agent Skills-клиентов): **глубокое многоагентное исследование** — от одной строки темы до отчёта с проверяемыми источниками и цитатами.

Основан на официальном скилле команды Gemini [google-gemini/demolab → deep-research](https://github.com/google-gemini/demolab) (Apache-2.0) и доработан для OpenCode: добавлены интервью с пользователем, обязательный чекпоинт с планом, академический профиль источников и требования к отчёту.

## Что делает

1. **Интервью (1–3 раунда).** Не нужно писать подробный промпт — достаточно одной строки темы. Скилл задаёт наводящие вопросы с готовыми вариантами и рекомендованными дефолтами: цель, рамки (период / география / дисциплина), углы рассмотрения, типы источников, формат результата. Ответ «не знаю / решай сам» → берётся рекомендованный дефолт. Если подробный бриф уже дан — скилл не допрашивает, а только отражает его и спрашивает про реальные пробелы.
2. **Бриф.** 6–10 пунктов на подтверждение: вопрос, границы, исключения, обязательные ответы, правила источников, формат, допущения.
3. **План — обязательный чекпоинт.** 3–5 непересекающихся подвопросов с подпунктами: какие данные извлекать (размеры эффектов d/g/r с CI, гетерогенность I², N, дизайн), какие базы и API использовать; отдельные пункты — про методологические ограничения / риски смещения и про разногласия, нулевые результаты и открытые вопросы. Без подтверждения плана субагенты не запускаются.
4. **Сбор.** Параллельные `general`-субагенты (3–5, по одному на подвопрос) с бюджетом 8–12 шагов поиска каждый; `websearch` + `webfetch` + `browser`; проверка утверждений по первоисточникам, точные цитаты, DOI/PMID и метаданные. При пробелах — точечный follow-up субагентa через `sessionID`.
5. **Синтез и отчёт.** Markdown-отчёт на языке пользователя (по умолчанию русский): Summary → Scope & Method → Findings с inline-цитатами → Synthesis → Limitations & Unresolved → References. Сохраняется в `research/<YYYY-MM-DD>-<slug>.md`; в чат — краткий итог и путь к файлу.

## Академический профиль

- Приоритет источников: рецензируемые статьи, систематические обзоры и метаанализы, конференции, препринты (помечаются как не прошедшие рецензирование), официальные данные и стандарты.
- Поиск через `webfetch` (без API-ключей): OpenAlex, Crossref, arXiv, Europe PMC, Semantic Scholar + `websearch`.
- Для каждой ключевой статьи фиксируются: авторы, год, журнал, DOI/arXiv/PMID, тип исследования, выборка, ключевая цифра с точной цитатой, ограничения, статус рецензирования.
- Отсев SEO/контент-ферм, дублей (ResearchGate, Scribd) и отозванных работ; отдельно фиксируются публикационное смещение, расхождения между источниками и пробелы.
- Запрещено выдумывать ссылки, DOI, цифры и цитаты; оценки «по абстракту» или из сниппета помечаются.

## Установка

### OpenCode — глобально (Windows PowerShell)

```powershell
git clone https://github.com/trofimtrotro/better-deep-research.git "$env:USERPROFILE\.config\opencode\skills\better-deep-research"
```

### OpenCode — глобально (Linux / macOS)

```bash
git clone https://github.com/trofimtrotro/better-deep-research.git ~/.config/opencode/skills/better-deep-research
```

### Через skills CLI (глобально, для поддерживаемых агентов)

```bash
npx skills add trofimtrotro/better-deep-research -g -y
```

### Только для проекта

```powershell
git clone https://github.com/trofimtrotro/better-deep-research.git .opencode/skills/better-deep-research
```

OpenCode автоматически находит скиллы в `~/.config/opencode/skills/<id>/SKILL.md` и `.opencode/skills/<id>/SKILL.md`. После установки скилл появится в списке доступных с ID `better-deep-research` (перезапуск не нужен — конфиги и скиллы подхватываются на лету).

## Использование

- «`deep research: как режим сна влияет на память и успеваемость студентов`» — скилл начнёт с вопросов, покажет бриф и план, после «ок» запустит субагентов и соберёт отчёт.
- «`глубокое исследование: ...`» или `@better-deep-research` — тоже сработает.
- Можно сразу дать подробный бриф (вопрос, рамки, срок, формат) — тогда интервью будет минимальным.
- Для простых фактовых вопросов скилл не используется — там достаточно обычного поиска.

## Проверка

Первый прогон (2026-12-20, OpenCode 2.6.6): тема «влияние режима сна на консолидацию памяти и академическую успеваемость студентов» → 5 параллельных субагентов → 53 источника с DOI/PMID (28 метаанализов и систематических обзоров), отчёт ~4,7 тыс. слов, 3 таблицы, inline-цитаты. Для сравнения: Gemini Deep Research по тому же вопросу дал ~3,5 тыс. слов и 157 ссылок, значительная часть которых — дубли ResearchGate и не-академические домены.

## Ограничения

- Не систематический обзор по PRISMA: один оркестратор + субагенты, без двойного независимого скрининга.
- Качество зависит от доступности поиска и модели; часть статей платная — цифры из абстрактов помечаются.
- Чекпоинт требует участия пользователя; в неинтерактивном запуске скилл фиксирует допущения и продолжает.
- Нужны инструменты `websearch` и `webfetch`; `browser` и субагенты используются при наличии, иначе поиск идёт напрямую.

## Структура

- `SKILL.md` — сам скилл (frontmatter + инструкции).
- `README.md`, `LICENSE` (Apache-2.0), `NOTICE` — документация, лицензия и атрибуция.

## English (brief)

`better-deep-research` is an OpenCode-oriented agent skill for multi-agent deep research: it interviews the user to shape a vague topic into a precise brief, presents a plan for approval, spawns parallel subagents with bounded search budgets, verifies claims against primary sources, and produces a cited Markdown report. For scientific topics it adds an academic profile (OpenAlex / Crossref / arXiv / Europe PMC / Semantic Scholar, DOI/PMID metadata, study type, publication-bias and disagreement checks). Based on the `deep-research` skill from [google-gemini/demolab](https://github.com/google-gemini/demolab) (Apache-2.0), substantially extended. Install: `git clone https://github.com/trofimtrotro/better-deep-research.git ~/.config/opencode/skills/better-deep-research` or `npx skills add trofimtrotro/better-deep-research -g -y`.

## Лицензия и благодарности

Apache License 2.0 — см. `LICENSE`. Основано на скилле `deep-research` из репозитория [google-gemini/demolab](https://github.com/google-gemini/demolab) (© Google, Apache-2.0); перечень изменений — в `NOTICE`.
