# Инструкция: как использовать REAPER через Codex и MCP

Эта инструкция описывает, как работать с REAPER из Codex через Reaper-MCP: проверять подключение, читать проект, создавать MIDI, хьюманизировать партии, делать бас, барабаны, управлять треками и автоматизировать параметры.

## Что уже настроено

В Codex подключен MCP-сервер `reaper`:

```text
/Users/olegkrasnov/Documents/GitHub/Reaper-MCP/.venv/bin/reaper-mcp
```

В проект добавлены:

- skills для REAPER: `.codex/skills/reaper-*`;
- роли агентов: `agents/reaper/`;
- готовые prompt-команды: `commands/reaper/`;
- копии команд в `~/.codex/prompts/reaper-*.md`.

## Что нужно делать перед каждой сессией

1. Открой REAPER.
2. Открой нужный `.rpp` проект или создай новый.
3. Запусти Lua bridge:
   - `Actions -> Show action list`;
   - если скрипт уже добавлен, найди `reaper_mcp_server.lua` и нажми `Run`;
   - если скрипта нет, нажми `Load ReaScript...`;
   - выбери файл:

```text
/Users/olegkrasnov/Documents/GitHub/Reaper-MCP/reaper_scripts/reaper_mcp_server.lua
```

4. Открой новую сессию Codex или перезапусти Codex, если MCP-сервер был добавлен только что.
5. Сначала попроси Codex проверить подключение.

Пример:

```text
Проверь подключение к REAPER через MCP. Ничего не меняй в проекте, только прочитай состояние.
```

## Первый smoke test

В Codex можно написать:

```text
Используй REAPER MCP smoke test. Проверь, что сервер отвечает, REAPER открыт, Lua bridge работает, и прочитай базовую информацию о проекте. Ничего не создавай и не удаляй.
```

Если все хорошо, Codex должен вернуть примерно такую информацию:

- проект открыт;
- tempo/meter прочитаны;
- выбранные треки/items видны;
- MCP bridge отвечает.

Если Codex пишет `No response from REAPER`, почти всегда причина в том, что Lua script не запущен в REAPER.

## Как правильно давать задачи Codex

Хороший prompt должен содержать:

- где работать: REAPER;
- что является исходным материалом: selected MIDI item, selected track, time selection, region;
- что нужно получить: бас, барабаны, вариация, automation, humanization;
- стиль: pop, funk, Motown, trap, ambient, rock, orchestral и т.д.;
- режим безопасности: создать копию или можно заменить оригинал.

Безопасная формула:

```text
REAPER: прочитай выбранный MIDI item, создай новую версию на отдельном item/track, оригинал не трогай. Стиль: ...
```

## Базовые команды

### Прочитать контекст проекта

```text
REAPER: прочитай текущий контекст проекта через MCP. Ничего не меняй. Покажи tempo, meter, selected tracks, selected items, regions, FX на выбранных треках и краткое описание выбранного MIDI.
```

Используй это перед любой сложной операцией. Codex сначала должен понять, что выбрано.

### Создать бас на основе гармонии

Перед запросом выдели MIDI item с аккордами или гармонией.

```text
REAPER: прочитай выбранный MIDI item с гармонией и создай басовую партию на новом треке. Стиль Motown, 8 тактов, живой грув, проходящие ноты к сменам аккордов, легкая хьюманизация. Оригинальный MIDI не трогай.
```

Другие варианты:

```text
Сделай funk bassline из выбранных аккордов: синкопы, ghost notes, короткие длительности, умеренная сложность.
```

```text
Создай electronic sub bass из выбранной гармонии: в основном root notes, gaps под sidechain, минимум лишних нот.
```

### Создать барабанную партию

Можно выделить time selection или region, где нужны барабаны.

```text
REAPER: создай drum MIDI на новом треке в выбранном time selection. Стиль modern pop, 4 такта, kick/snare/hat skeleton, ghost notes, fill в конце 4-го такта, velocity variation, оригинальные треки не меняй.
```

Для развития уже записанных барабанов:

```text
REAPER: продублируй выбранный drum MIDI item и сделай версию плотнее для припева: больше hi-hat movement, crash на сильных долях, fill перед концом секции. Оригинал сохрани.
```

### Хьюманизировать MIDI

Перед запросом выдели MIDI item.

```text
REAPER: продублируй выбранный MIDI item и хьюманизируй копию. Сделай легкие изменения timing, velocity и note length, но сохрани общий groove и downbeats.
```

Более конкретно:

```text
Хьюманизируй выбранный piano MIDI как live pop: timing variation до 10 ms, velocity variation умеренная, сильные доли стабильные.
```

```text
Хьюманизируй selected drum MIDI как funk/R&B: ghost notes тише, backbeat стабильный, hi-hat чуть живее по velocity.
```

### Редактировать MIDI

```text
REAPER: прочитай выбранный MIDI item и создай новую версию, где мелодия становится более выразительной: добавь passing tones, измени ритм во второй половине фразы, но сохрани узнаваемый контур.
```

```text
REAPER: упрости выбранный MIDI item для куплета. Меньше нот, больше пространства, оставь только важные chord tones. Сделай копию.
```

```text
REAPER: сделай variation B для выбранной melody line в стиле synthwave. Новый item, оригинал не менять.
```

### Дублировать, копировать, удалять треки

Безопасное дублирование:

```text
REAPER: продублируй выбранный трек вместе с FX, routing и MIDI items. Новый трек назови "AI Bass Variation".
```

Копирование структуры без MIDI:

```text
REAPER: создай копию выбранного instrument track с теми же FX и routing, но без media items. Назови "AI Lead Draft".
```

Удаление лучше формулировать явно:

```text
REAPER: удали трек с именем "AI Draft 03". Перед удалением проверь, что это именно этот трек, и сообщи что удаляешь.
```

## Автоматизация FX, инструментов и MIDI CC

Перед automation желательно выбрать track и time selection.

### Filter sweep

```text
REAPER: на выбранном synth track найди filter cutoff parameter или подходящий FX parameter. В выбранном time selection создай плавный filter sweep снизу вверх. Не удаляй существующую automation.
```

### Reverb throw

```text
REAPER: на выбранном vocal/lead track создай reverb throw в конце выбранного региона. Лучше автоматизировать send volume или wet parameter. Сделай эффект только на последней фразе.
```

### MIDI CC expression

```text
REAPER: для выбранного orchestral MIDI item добавь плавную expression automation через MIDI CC11 и dynamics через CC1. Не меняй ноты, только CC.
```

### Sidechain feel

```text
REAPER: настрой sidechain-style pumping для выбранного bass track от kick track. Если возможно, используй stock REAPER tools. Сначала проверь routing и названия треков.
```

## Готовые prompt-команды

В проекте лежат файлы:

```text
commands/reaper/context.md
commands/reaper/smoke-test.md
commands/reaper/edit-midi.md
commands/reaper/humanize-midi.md
commands/reaper/generate-bass.md
commands/reaper/generate-drums.md
commands/reaper/duplicate-track.md
commands/reaper/automate-fx.md
```

Их можно использовать как шаблоны. В новых сессиях Codex они также скопированы в:

```text
~/.codex/prompts/reaper-*.md
```

Если твоя версия Codex показывает custom prompts как slash-команды, ищи команды с именами вроде:

```text
reaper-context
reaper-smoke-test
reaper-generate-bass
reaper-generate-drums
reaper-humanize-midi
reaper-automate-fx
```

Если slash-команды не отображаются, просто открой нужный файл из `commands/reaper/` и вставь его содержимое в Codex вместе со своей задачей.

## Когда использовать роли агентов

Роли лежат в `agents/reaper/`. Это не обязательно отдельные процессы, а понятные рабочие роли:

- `session-operator`: подключение, треки, items, regions, подготовка проекта;
- `midi-composer`: мелодии, гармония, вариации, MIDI editing;
- `groove-drummer`: барабаны, fills, groove, velocity;
- `bass-arranger`: бас на основе гармонии;
- `fx-automation-engineer`: plugins, envelopes, MIDI CC, routing;
- `safety-reviewer`: проверка рискованных операций.

Пример запроса:

```text
REAPER: действуй как bass-arranger. Прочитай выбранные аккорды и создай новую басовую партию в стиле Motown. Оригинал не меняй.
```

```text
REAPER: действуй как fx-automation-engineer. На выбранном synth track автоматизируй cutoff в выбранном time selection.
```

## Безопасные правила

- Для генерации новых идей проси Codex создавать новый track, item или take.
- Для destructive операций явно пиши, что можно заменить или удалить.
- Перед серьезной генерацией сначала попроси `context`.
- Перед удалением всегда называй точное имя трека или item.
- Для важных проектов сначала сохрани копию `.rpp`.
- Если REAPER зависает или не отвечает, останови задачу и перезапусти Lua bridge.

## Хороший рабочий цикл

1. Выдели материал в REAPER: track, item или time selection.
2. Попроси Codex прочитать контекст.
3. Попроси создать вариант, не трогая оригинал.
4. Послушай результат в REAPER.
5. Попроси уточнение: проще, плотнее, другой стиль, меньше нот, больше groove.
6. Только после выбора удачной версии проси заменить или удалить черновики.

Пример полного цикла:

```text
REAPER: прочитай selected MIDI item и кратко опиши гармонию, ритм и диапазон. Ничего не меняй.
```

```text
Теперь создай на новом треке bassline в стиле modern pop. Пусть он следует гармонии, не конфликтует с kick, и будет достаточно простым для куплета.
```

```text
Сделай вторую версию этого баса плотнее для припева: больше движения восьмыми, но без перегруза. Оригинальную версию сохрани.
```

```text
Хьюманизируй вторую версию слегка: velocity и note length, timing почти не трогать.
```

## Частые проблемы

### Codex не видит REAPER

Проверь:

- REAPER открыт;
- `reaper_mcp_server.lua` запущен через Actions;
- Codex перезапущен после настройки MCP;
- `codex mcp list` показывает `reaper enabled`.

### Codex видит MCP, но команды к REAPER не проходят

Обычно Lua bridge не запущен или REAPER занят тяжелой операцией. Запусти Lua script снова.

### Слишком много инструментов MCP

Сейчас включен профиль `full`. Если Codex будет путаться или тормозить, можно заменить профиль в `~/.codex/config.toml`:

```toml
env = { REAPER_MCP_PROFILE = "composition" }
```

Для микса:

```toml
env = { REAPER_MCP_PROFILE = "mixing" }
```

После изменения config перезапусти Codex.
