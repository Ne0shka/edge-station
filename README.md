# Edge Station

> Это неофициальный форк. Space Station 14 и движок [Robust Toolbox](https://github.com/space-wizards/RobustToolbox) разрабатываются Space Wizards Federation; Edge Station не связан с ними.

[Space Station 14](https://github.com/space-wizards/space-station-14) · [Документация SS14](https://docs.spacestation14.com/) · [Сообщество The Edge в Discord](https://discord.gg/WDXx8vf2ua)

## О репозитории

Edge Station — сборка игрового проекта The Edge на базе Space Station 14.

## Структура репозитория

| Путь | Назначение |
|---|---|
| `Content.Shared` | Общие компоненты, системы, события и сетевые состояния |
| `Content.Server` | Серверная игровая логика, раунд, команды, менеджеры |
| `Content.Client` | Клиент, интерфейс, ввод и визуал |
| `Resources` | YAML-прототипы, карты, локализация, текстуры, звук |
| `RobustToolbox` | Submodule движка |
| `Content.*Tests`, `Tools` | Тесты и инструменты разработки |

## Сборка

### Требования

- Git;
- Python 3;
- .NET 10 SDK;
- для NixOS — Nix с flakes (всё необходимое даёт devShell).

### NixOS / Nix

В репозитории есть `flake.nix`, `flake.lock` и `shell.nix`:

```bash
nix develop
# или, если установлены direnv и nix-direnv:
direnv allow
```

### Сборка

```bash
python3 RUN_THIS.py
dotnet build
./runserver.sh    # сервер
./runclient.sh    # клиент
```

`RUN_THIS.py` устанавливает git-хуки и инициализирует submodule `RobustToolbox`. Для Windows предусмотрены `runserver.bat` и `runclient.bat`.

## Разработка

### Ветки

- `upstream` — локальное зеркало ветки `master` апстрима (`space-wizards/space-station-14`). Собственные коммиты в неё не попадают; ветка нужна для синхронизации и сравнения.
- `master` — основная ветка разработки; сюда идут обычные PR.
- `edge/*` — ветки крупных обновлений и долгих работ. Ответвляются от `master`, периодически вливают `master` в себя и возвращаются в `master` через PR.
- `beta` — тестовая игровая ветка: получает изменения из `master` для проверки на тестовом сервере.
- `stable` — основная игровая ветка: получает проверенные изменения из `beta`/`master` и используется на игровом сервере.

Схема продвижения:

```text
upstream ──► master ──► beta ──► stable
                  └──► edge/* ──► master
```

- В `beta` и `stable` не делаются независимые коммиты с функциями: только merge/PR из предыдущей ветки. Иначе они начнут расходиться с `master`, и переносить изменения станет сложнее.
- Срочные исправления: ветка от `stable` → PR в `stable` → перенос обратно в `master` и `beta`.
- Для небольших правок используйте короткие ветки от `master`; `edge/*` оставляйте для крупных обновлений, чтобы не держать долгоживущие ветки без необходимости.
- `upstream` обновляется через `git fetch upstream`, после чего свежий `upstream/master` вливается в `master`.
- Перед PR прочитайте [CONTRIBUTING.md](CONTRIBUTING.md).

### Правила изменений

- Изменения следует по возможности держать в новых файлах и собственных каталогах (`Content.*/_Edge`, `Resources/Prototypes/_Edge`), а не править upstream-файлы. При изменениях в upstream-файлах пользуйтесь комментариями: в C# — `// EDGE START` / `// EDGE END`, в YAML — `# EDGE START` / `# EDGE END`.
- Для новых компонентов, прототипов, CVar и миграций используйте префикс `Edge`/`edge`, чтобы не пересекаться с апстримом и другими форками.
- Не редактируйте `Resources/Locale/en-US` в форке: английская локализация тянется с апстрима. Для перевода используйте `Resources/Locale/ru-RU`.

## Полезные материалы

- [Git for the SS14 Developer](https://docs.spacestation14.com/en/general-development/setup/git-for-the-ss14-developer.html)
- [Pull Request Guidelines](https://docs.spacestation14.com/en/general-development/codebase-info/pull-request-guidelines.html)
- [Codebase Organization](https://docs.spacestation14.com/en/general-development/codebase-info/codebase-organization.html)
- [Conventions](https://docs.spacestation14.com/en/general-development/codebase-info/conventions.html)
- [Forking Tips](https://docs.spacestation14.com/en/general-development/tips/forking.html)
- [SS14 Release Model](https://docs.spacestation14.com/en/general-development/codebase-info/releases.html)
- [Кодекс поведения Edge Station](CODE_OF_CONDUCT.md)

## Лицензия

- Код, унаследованный от Space Station 14, распространяется по **MIT** (`LICENSE.TXT`, © Space Wizards Federation).
- Оригинальный код и YAML-контент Edge Station распространяются по **AGPL-3.0-only** (`LICENSE-AGPLv3.txt`).
- Русская локализация из Space Syndicate и минимальные патчи для её работы распространяются по **MIT**; авторы и источник указаны в [ATTRIBUTION.md](Resources/Locale/ru-RU/ATTRIBUTION.md).
- Ассеты (графика, звук, карты) лицензируются отдельно в соответствии с метаданными.
- Движок Robust Toolbox распространяется по собственным лицензиям; см. `RobustToolbox/legal.md`.
- Подробное разграничение лицензий — в [LICENSING.md](LICENSING.md).
