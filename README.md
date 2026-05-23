# Music Production With MCP

Проект для разработки Codex-управляемых музыкальных инструментов поверх MCP:

- MuseScore Studio 4: анализ нотного материала, гармонизация, вариации мелодий, создание аккомпанемента, работа с голосами и партитурой.
- REAPER: редактирование MIDI, управление треками, автоматизация параметров, FX/VST-инструменты, хьюманизация, барабаны, басовые партии и аранжировка.

## Почему MCP

MCP дает Codex агенту управляемый набор инструментов вместо хаотичного кликанья по UI. Для музыки это особенно важно: агент должен видеть текущий музыкальный контекст, предлагать варианты и выполнять точечные действия в нотном редакторе или DAW.

## Выбор базовых серверов

### MuseScore

Стартовый выбор: `ghchen99/mcp-musescore`.

Причина: проект уже ориентирован на MuseScore 3.x/4.x, использует QML-плагин MuseScore и WebSocket-мост, имеет Python MCP-сервер и набор нотных операций для навигации, ввода нот, работы с длительностями, тактами, лирикой и партитурой. Это лучше ложится на сценарии “проанализируй мелодию, предложи гармонию, добавь вариант в партитуру”, чем более узкие или менее зрелые варианты.

### REAPER

Стартовый выбор: `xDarkzx/Reaper-MCP`.

Причина: он ближе всего к нужному музыкальному workflow: треки, MIDI, humanize/quantize, FX, automation/envelopes, drum/chord patterns, routing, mix/master и анализ. Для этого проекта важнее не “100% доступ ко всем ReaScript функциям”, а готовые музыкальные абстракции, которые Codex сможет безопасно вызывать из промптов.

Подробная аргументация и альтернативы: `docs/mcp-selection.md`.

## Целевая архитектура

```mermaid
flowchart LR
    Codex[Codex / MCP client]
    Music[Music intelligence layer]
    MS[MuseScore MCP adapter]
    RP[REAPER MCP adapter]
    MuseScore[MuseScore Studio 4]
    Reaper[REAPER]

    Codex --> Music
    Music --> MS
    Music --> RP
    MS --> MuseScore
    RP --> Reaper
```

Ключевая идея: не смешивать музыкальную логику и низкоуровневое управление приложениями. Гармонизация, вариации, бас, барабаны и хьюманизация должны быть отдельным слоем, который затем пишет результат в MuseScore или REAPER через MCP.

## Структура

```text
.
├── .codex/
│   └── skills/
├── AGENTS.md
├── README.md
├── agents/
│   └── reaper/
├── commands/
│   └── reaper/
├── configs/
│   └── codex-mcp.example.toml
└── docs/
    ├── architecture.md
    ├── codex-workflow.md
    ├── mcp-selection.md
    ├── reaper-codex-pack.md
    └── roadmap.md
```

## Следующий практический шаг

1. Клонировать выбранные MCP-серверы рядом с этим репозиторием или добавить их как git submodule/vendor-dependencies.
2. Настроить локальный MCP config для Codex по образцу `configs/codex-mcp.example.toml`.
3. Проверить отдельные smoke tests:
   - MuseScore: открыть score, запустить QML plugin, запросить текущую позицию/вставить тестовую ноту.
   - REAPER: открыть project, запустить Lua bridge, получить список треков, создать тестовый MIDI item.
4. После smoke tests добавить в этот репозиторий собственный слой музыкальных операций.

## REAPER Codex Pack

Для REAPER добавлен стартовый набор ролей, skills и prompt-команд:

- skills: `.codex/skills/reaper-*`;
- агенты-роли: `agents/reaper/`;
- команды: `commands/reaper/`;
- описание: `docs/reaper-codex-pack.md`;
- пользовательская инструкция на русском: `docs/reaper-user-guide.ru.md`.
