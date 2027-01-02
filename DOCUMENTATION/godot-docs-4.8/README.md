# Godot 4.8 — локальная документация

Официальная документация Godot **4.8** в исходном формате **reStructuredText (.rst)** — это тот же текст, из которого собирается сайт docs.godotengine.org, но в виде обычных текстовых файлов. По ним удобно и быстро искать агенту: `rg`, `grep`, любой редактор.

- Источник: https://github.com/godotengine/godot-docs, ветка `4.8`
- Коммит: `d9f779cf200bef3c865a76aa9b2e61cd90e85ed3`
- Скачано: 2027-01-02
- Лицензия: CC BY 3.0 — см. `LICENSE.txt`
- Онлайн-версия: https://docs.godotengine.org/en/4.8/

## Что внутри

```
godot-docs-4.8/
├── index.rst                 # оглавление
├── classes/                  # справочник классов и API (class_*.rst)
├── tutorials/                # гайды: 2D/3D, скрипты, физика, рендер, экспорт...
├── getting_started/          # введение, установка, первый проект
├── engine_details/           # внутренности движка, сборка, C++
├── community/                # сообщество, участие
├── about/                    # лицензии, релизы, FAQ
├── LICENSE.txt
└── UPSTREAM_README.md        # README из официального репозитория
```

## Как быстро искать

```sh
# Найти класс / метод / свойство / сигнал
rg -n "class_name CanvasItem" DOCUMENTATION/godot-docs-4.8/classes
rg -n "func queue_free|queue_free\(" DOCUMENTATION/godot-docs-4.8/classes

# Открыть конкретный класс (имя файла — в нижнем регистре, без подчёркиваний)
less DOCUMENTATION/godot-docs-4.8/classes/class_animationplayer.rst

# Найти тему в гайдах
rg -l -i "export.*Windows|exporting for windows" DOCUMENTATION/godot-docs-4.8/tutorials
rg -n -i "CharacterBody3D" DOCUMENTATION/godot-docs-4.8/tutorials
```

Справочник классов лежит в `classes/class_<имя_в_нижнем_регистре>.rst`, например `class_node3d.rst`, `class_characterbody3d.rst`, `class_animationplayer.rst`.

## Правило

При работе с движком **сначала ищи ответ здесь**, потом пиши код. Не полагайся на память и не выдумывай API — версия должна совпадать с 4.8. Если в документации ответа нет, так и скажи и проверь через сам Godot 4.8 или минимальный тест.
