# DVC — как храним тяжёлые ассеты

Тяжёлые файлы (PNG-концепты, рендеры, GLB-модели) **не лежат в git**. В git хранятся только маленькие файлы-указатели `*.dvc`, а сами файлы — в DVC-хранилище на арендованном SSH-сервере. Тексты (`*.md`, `*.pipe`) остаются в git как обычно.

## Что уже настроено

- Установлен DVC 3.68 с SSH-поддержкой: `uv tool install "dvc[ssh]"` (бинарник `~/.local/bin/dvc`).
- В корне репозитория инициализирован DVC: `.dvc/config`, `.dvc/.gitignore`, `.dvcignore`.
- Все бинарные ассеты в `arts/` взяты под DVC (рядом с каждым `*.png` / `*.glb` лежит `*.dvc`, а сами файлы перечислены в `arts/**/.gitignore`).
- Настроен remote по умолчанию:

  ```ini
  [core]
      remote = storage
  ['remote "storage"']
      url = ssh://USER@HOST/srv/dvc/game-team
  ```

  Сейчас это **плейсхолдер** — доступ к серверу появится позже.

## Когда дадут SSH-сервер — что сделать (5 минут)

1. Убедиться, что доступ по ключу работает (ключ уже прописан в `~/.ssh/config`):

   ```sh
   ssh <алиас_из_ssh_config> 'echo ok'
   ```

2. Создать папку под хранилище на сервере (путь можно поменять, тогда поменяй его и в URL ниже):

   ```sh
   ssh <алиас_из_ssh_config> 'mkdir -p /srv/dvc/game-team'
   ```

3. Прописать реальный URL и доступ в `.dvc/config` (в репозитории, не в git-истории секретов — пароли сюда не пишем, только ключ):

   ```sh
   dvc remote modify storage url ssh://HOST/srv/dvc/game-team
   dvc remote modify storage user root          # если нужен другой юзер — поменяй
   dvc remote modify storage keyfile ~/.ssh/harness_ed25519
   # при нестандартном порте: dvc remote modify storage port 2222
   ```

   Если используется алиас из `~/.ssh/config`, можно оставить `ssh://HOST/...` без ручного user/keyfile — авторизация подхватится из конфига, но явные `user`/`keyfile` надёжнее.

4. Залить текущие ассеты в хранилище:

   ```sh
   dvc push
   ```

5. Проверить, что всё на месте:

   ```sh
   dvc status -c        # должно быть "Data and pipelines are up to date"
   ```

6. Закоммитить и запушить в GitHub:

   ```sh
   git add .dvc .dvcignore DOCUMENTATION README.md arts
   git commit -m "DVC: тяжёлые ассеты в SSH-хранилище, конфиг и документация"
   git push
   ```

## Ежедневная работа

**Добавить/обновить тяжёлый ассет** (PNG, GLB, видео, звук и т.п.):

```sh
dvc add arts/<объект>/vN/<файл>.png
git add arts/<объект>/vN/<файл>.png.dvc arts/<объект>/vN/.gitignore
git commit -m "arts: добавил ..."
dvc push
git push
```

`dvc add` сам создаст `<файл>.dvc` и добавит сам файл в `.gitignore` рядом с ним. В git попадёт только указатель.

**Забрать проект на другой машине:**

```sh
git clone https://github.com/mibazarow/game-team.git
cd game-team
dvc pull    # скачает тяжёлые ассеты с SSH-сервера
```

Нужен доступ к тому же SSH-серверу (ключ/пользователь из `~/.ssh/config`) и установленный `dvc[ssh]`.

**Проверить состояние:**

```sh
dvc status          # что изменилось локально
dvc status -c       # синхронизировано ли с сервером
dvc list .          # что вообще под DVC
```

## Правила

- Не коммитить в git сами `*.png`/`*.glb` из-под DVC — только `*.dvc`-указатели и `.gitignore`.
- Пароли/токены в `.dvc/config` не хранить. Для личных, не общих настроек — `.dvc/config.local` (он в `.dvc/.gitignore`).
- Тексты и исходники (`.md`, `.pipe`) — в git, без DVC.
- Сервер должен иметь папку `/srv/dvc/game-team` и права на запись для того пользователя, от которого ходит DVC.
- Пока сервер не настроен, `dvc push` будет падать — это нормально; локальная копия файлов лежит в `.dvc/cache` (в git не попадает).
- Резервная копия ассетов = `.dvc/cache` на этой машине + папка на сервере после первого `dvc push`.
