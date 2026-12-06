# Подключение Superpowers

[Superpowers](https://github.com/obra/superpowers) — набор навыков разработки
от спецификации: brainstorming, writing-plans, subagent-driven-development и другие.
Каждый навык — каталог с файлом `SKILL.md`, инструкцией для агента. Подключите
Superpowers до начала работы по ТЗ одним из двух способов.

## Навыки в репозитории

Так подключено на занятии. Навыки лежат в проекте и работают в любом агенте,
который читает навыки из репозитория (Codex, Claude Code, Cursor, OpenCode и другие),
и только в этом проекте.

Скопируйте каталоги из `skills/` репозитория Superpowers в каталог навыков проекта —
`.agents/skills/` (Claude Code читает `.claude/skills/`: сделайте его ссылкой на
`.agents/skills` или скопируйте туда же) — и закоммитьте. Лицензия Superpowers — MIT:
её файл `LICENSE` положите рядом.

```bash
git clone --depth 1 https://github.com/obra/superpowers /tmp/superpowers
cp -r /tmp/superpowers/skills/* .agents/skills/
```

## Плагин агента

Плагин ставится в агента, обычно сразу для всех ваших проектов, и обновляется сам.

| Агент | Установка |
| --- | --- |
| Claude Code | `/plugin install superpowers@claude-plugins-official` |
| Codex CLI | `/plugins` → найти `superpowers` → Install Plugin |
| Cursor | в чате агента `/add-plugin superpowers` |
| OpenCode | промпт агенту: `Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md` |
| Kimi Code | `/plugins install https://github.com/obra/superpowers` |
| Qwen Code | `qwen extensions install obra/superpowers` |
| Gemini CLI | `gemini extensions install https://github.com/obra/superpowers` |

Остальные агенты — [README Superpowers](https://github.com/obra/superpowers#installation),
сверено 25.10.2026.

## Проверка

Откройте новую сессию агента в проекте: навыки подключаются при её старте. Спросите
агента, какие навыки Superpowers ему доступны, — в ответе должны быть brainstorming
и writing-plans. В работе по ТЗ агент называет навык, который загрузил, и действует
по нему.
