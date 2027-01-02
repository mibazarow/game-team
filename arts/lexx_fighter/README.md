# LEXX fighter — паспорт объекта

## ✅ ФИНАЛ: v2

Финальная 3D-модель корабля лежит в **`v2/`**:

- `v2/LEXX_fighter_v2.glb` — 3D-модель (брать её);
- `v2/LEXX_fighter_v2.png` — финальный рендер, 1920×1080;
- `v2/LEXX_fighter_v2.pipe` — исходник для Bob-Pipe.

## Версии

| Папка | Статус | Что это |
|---|---|---|
| [`v1/`](v1/) | архив, не используем | первая процедурная сборка (Bob), ~40k треугольников |
| [`v2/`](v2/) | **финал, берём её** | процедурная сборка по концепту: броня, янтарная кабина, дельта-крылья с мембранами, двигатели с «парусами», жвалы, биомасса; ~54k треугольников |
| [`v3/`](v3/) | альтернативный концепт | photo-to-3D автогенерация по референсу: `model_lite.glb` (100k), `model.glb` (700k), `model.stl`, превью и рендеры. Подробности — в [`v3/README.md`](v3/README.md) |

## Концепт-арты (референсы)

В [`concepts/`](concepts/):

- `LEXX_fighter_biomech.png` — основное направление, по которому делалась v2;
- `LEXX_ship_biomech.png` — ранний биомех-концепт;
- `LEXX_ship_insectoid.png` — «слишком буквальная муха»;
- `LEXX_ship_isometric.png` — самый первый концепт.

## Перегенерировать v2

```sh
BOB=~/Documents/MY_PROJECTS_REPOSITORY/MINE_PROGRAMMS/bob/target/bob-metal
"$BOB" eval --cpu --render arts/lexx_fighter/v2/LEXX_fighter_v2.png \
  --out arts/lexx_fighter/v2/LEXX_fighter_v2.glb --scene arts/lexx_fighter/v2/LEXX_fighter_v2.pipe
```

## Как добавлять новые версии

Каждая следующая итерация — новая папка `v4/`, `v5/` и т.д. рядом. Внутри — свои модель/рендер/исходник (или что есть), статус версии обновляется в этой таблице. Тяжёлые файлы (`*.glb`, `*.stl`, `*.png`) берутся под DVC, тексты (`*.pipe`, `*.md`, `*.json`, `*.jpg`) — в git.
