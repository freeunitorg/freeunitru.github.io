# Установите FreeUnit

Инструкция для ИИ-агента (и для тех, кто спешит). FreeUnit — веб-сервер
приложений, форк NGINX Unit, который поддерживает сообщество. Текущий релиз:
1.37.3 (проверьте https://github.com/freeunitorg/freeunit/releases/latest).

## Правила для агента

- Вам нужен шелл на машине, которая будет запускать сервер. На Windows
  используйте Docker из шелла WSL (не проверено).
- Перед установкой сообщите пользователю, какой вариант вы выбрали и почему.
  Пользователь может выбрать другой вариант.
- Эти шаги создают новую локальную установку с демо-приложением на PHP на
  порту 8300. Если Unit или FreeUnit уже установлен, остановитесь. Сообщите
  пользователю: демо-конфигурация заменяет всю конфигурацию сервера.
- Сначала определите ОС. На macOS используйте Homebrew. На остальных системах
  выберите первый подходящий вариант из списка ниже.
- Сначала проверьте, есть ли уже установка:

      for n in unitd freeunitd; do command -v "$n"; done
      ls /usr/sbin/unitd /usr/sbin/freeunitd /usr/local/sbin/unitd 2>/dev/null
      if command -v docker >/dev/null; then docker ps -a --filter name=freeunit; fi

  Если команда вывела программу, файл или контейнер, остановитесь. Сообщите
  пользователю, что вы нашли, и ничего не меняйте. Пустой вывод — это
  нормально, любой код возврата допустим.
- Перед отправкой конфигурации через `curl` прочитайте текущую:
  `curl --fail -sS --unix-socket SOCKET http://localhost/config`. Если сокет
  этого требует, добавьте `sudo`. Если ответ — пустая конфигурация
  `{"listeners": {}, "routes": [], "applications": {}}` (пробелы могут
  отличаться), продолжайте. Если ответ содержит что-то ещё или запрос не
  удался, остановитесь: ваш запрос заменит конфигурацию.
- Для демо нужен PHP. Другие языки добавляйте после проверки.
- Выполняйте по одной команде за раз. Останавливайтесь на первой ошибке.
  Показывайте пользователю команду и её вывод. Не пробуйте другой вариант без
  разрешения.
- Если порт 8300 занят, используйте другой. Для Docker измените первое число
  в `-p 127.0.0.1:8300:8300` и порт в проверочном `curl`.
- Спрашивайте пользователя, прежде чем устанавливать пакеты, использовать
  `sudo` или открывать порт.
- Слушайте только 127.0.0.1, пока пользователь не попросит большего.
- Не устанавливайте пакеты `unit` с unit.nginx.org: этот проект архивирован.
- Не сообщайте об успехе, пока последняя проверка не вернёт ожидаемый текст.

## Вариант 1: Docker (компилировать не нужно)

Образы: `ghcr.io/freeunitorg/freeunit:1.37.3-<variant>`, amd64 и arm64.
Варианты: `minimal`, `php-8.5`, `python-3.14`, `node-24`, `go-1.27`,
`ruby-4.0`, `wasm`. Полный список: https://docs.freeunit.org/installation/

Запускайте в новой пустой папке. Контейнер читает конфигурацию из
`/docker-entrypoint.d/` при старте. Внутри контейнера сервер слушает все
интерфейсы, а `-p` публикует его только на 127.0.0.1:

    mkdir hello
    echo '<?php echo "Hello from FreeUnit\n";' > hello/index.php
    echo '{
      "listeners": {"*:8300": {"pass": "applications/hello"}},
      "applications": {"hello": {"type": "php", "root": "/var/www/hello"}}
    }' > config.json
    docker run -d --name freeunit -p 127.0.0.1:8300:8300 \
      -v "$PWD/config.json:/docker-entrypoint.d/config.json:ro" \
      -v "$PWD/hello:/var/www/hello:ro" ghcr.io/freeunitorg/freeunit:1.37.3-php-8.5
    for i in $(seq 60); do
      docker logs freeunit 2>&1 | grep -q 'ready for start up' && break
      sleep 1
    done
    docker logs freeunit 2>&1 | grep -q 'ready for start up'   # fails after a timeout
    curl --fail --max-time 10 --retry 10 --retry-delay 1 --retry-all-errors http://127.0.0.1:8300/

## Вариант 2: пакеты

### macOS: Homebrew

Homebrew компилирует FreeUnit и PHP на машине (готовых бинарников в tap пока
нет), поэтому установка занимает время. Нужны инструменты командной строки
Xcode. Не используйте `sudo`:

    brew tap freeunitorg/unit https://github.com/freeunitorg/homebrew-unit
    brew install freeunitorg/unit/unit freeunitorg/unit/unit-php
    brew services start freeunitorg/unit/unit

Сначала настройте сервер. Затем проверьте работу:

    mkdir "$HOME/freeunit-hello"
    echo '<?php echo "Hello from FreeUnit\n";' > "$HOME/freeunit-hello/index.php"
    curl -sS -X PUT --data-binary '{
      "listeners": {"127.0.0.1:8300": {"pass": "applications/hello"}},
      "applications": {"hello": {"type": "php", "root": "'"$HOME"'/freeunit-hello"}}
    }' --unix-socket "$(brew --prefix)/var/run/unit/control.sock" http://localhost/config
    curl http://127.0.0.1:8300/

Журнал: `$(brew --prefix)/var/log/unit/unit.log`. Другие языки: `unit-python3`,
`unit-ruby`, `unit-perl`, `unit-java`, `unit-wasm`. После добавления модуля
перезапустите службу.

### Debian 13 (trixie), amd64

Пакеты `.deb` — это файлы релиза на GitHub (репозитория apt пока нет). Модулю
PHP нужен `libphp` из packages.sury.org, поэтому сообщите пользователю, что
это добавляет сторонний репозиторий:

    sudo apt-get update
    sudo apt-get install -y --no-install-recommends ca-certificates curl
    sudo curl -fsSL https://packages.sury.org/php/apt.gpg -o /usr/share/keyrings/sury-php.gpg
    printf 'Types: deb\nURIs: https://packages.sury.org/php/\nSuites: trixie\nComponents: main\nSigned-By: /usr/share/keyrings/sury-php.gpg\n' | sudo tee /etc/apt/sources.list.d/sury-php.sources
    sudo apt-get update
    BASE=https://github.com/freeunitorg/freeunit/releases/download/1.37.3
    curl -fLO "$BASE/SHA256SUMS"
    curl -fL -o 'freeunit_1.37.3-1~trixie_amd64.deb' "$BASE/freeunit_1.37.3-1.trixie_amd64.deb"
    curl -fL -o 'freeunit-php8.4_1.37.3-1~trixie_amd64.deb' "$BASE/freeunit-php8.4_1.37.3-1.trixie_amd64.deb"
    sha256sum -c --ignore-missing SHA256SUMS
    sudo apt-get install -y ./freeunit_1.37.3-1~trixie_amd64.deb ./freeunit-php8.4_1.37.3-1~trixie_amd64.deb
    sudo systemctl enable --now freeunit

Если проверка контрольной суммы не прошла, остановитесь. Сокет управления:
`/var/run/control.freeunit.sock`, журнал: `/var/log/freeunit.log`.

### Alpine 3.24 и edge

    apk add freeunit freeunit-php85 curl
    unitd

Команды Alpine выполняются от root, без `sudo`.

Версия там может быть старше последнего релиза (1.37.2 в 3.24 на момент
написания; `apk policy freeunit` показывает вашу, для продакшена предпочитайте
актуальный релиз). Для службы добавьте `freeunit-openrc` и используйте
`service freeunit start` вместо `unitd`. Сокет управления:
`/run/control.unit.sock`.

Для Debian и Alpine используйте конфигурацию и проверку из варианта 3 с сокетом
управления, который указан выше. Репозиториев apt и dnf пока нет: на других
системах используйте Docker или сборку из исходников.

## Вариант 3: сборка из исходников (компилируется на машине)

Debian или Ubuntu, с PHP:

    sudo apt-get update
    sudo apt-get install -y git curl build-essential libssl-dev libpcre2-dev php-dev libphp-embed
    git clone --depth 1 --branch 1.37.3 https://github.com/freeunitorg/freeunit
    cd freeunit
    ./configure --openssl
    ./configure php
    make
    sudo make install
    sudo unitd

Сохраните `--branch`: без него вы получите ветку разработки. Для других языков
выполните `./configure python`, `./configure ruby` и так далее перед `make`.
Сначала установите их пакеты разработки:
https://docs.freeunit.org/howto/source/

`unitd` устанавливается в `/usr/local` без файла службы: после перезагрузки он
не запускается. Остановите его командой
`sudo kill "$(cat /usr/local/var/run/unit/unit.pid)"`.

Сначала настройте сервер. Затем проверьте работу:

    sudo mkdir -p /var/www
    sudo mkdir /var/www/hello    # если папка уже есть, выберите другое имя
    echo '<?php echo "Hello from FreeUnit\n";' | sudo tee /var/www/hello/index.php
    sudo curl -sS -X PUT --data-binary '{
      "listeners": {"127.0.0.1:8300": {"pass": "applications/hello"}},
      "applications": {"hello": {"type": "php", "root": "/var/www/hello"}}
    }' --unix-socket /usr/local/var/run/unit/control.unit.sock http://localhost/config
    curl http://127.0.0.1:8300/

## Проверка

Проверьте, что последний `curl` выводит `Hello from FreeUnit`. Затем дайте
пользователю адрес, который можно открыть в браузере на той же машине:
http://127.0.0.1:8300/ (или порт, который вы выбрали). Там, где вы отправляете
конфигурацию через `curl`, проверьте, что ответ содержит
`"success": "Reconfiguration done."`. Этот запрос заменяет всю конфигурацию
сервера.

Если проверка не прошла, прочитайте журнал: `docker logs freeunit`,
`/var/log/unit.log` (Alpine), `/var/log/freeunit.log` (пакет Debian) или
`/usr/local/var/log/unit/unit.log` (сборка из исходников). Сокет управления
даёт полный контроль над сервером: никогда не публикуйте его в сети.

## Остановка, обновление, удаление

Сообщите пользователю, как остановить то, что вы запустили. Удаляйте только по
запросу.

| Установлено через | Остановить | Удалить |
|---|---|---|
| Docker | `docker stop freeunit` | `docker rm -f freeunit` |
| Homebrew | `brew services stop freeunitorg/unit/unit` | остановите, затем `brew uninstall unit-php unit` |
| Пакет Debian | `sudo systemctl stop freeunit` | `sudo systemctl disable --now freeunit`, затем `sudo apt-get remove freeunit freeunit-php8.4` |
| Пакет Alpine | если вы запускали службу, `service freeunit stop`, иначе `kill "$(cat /run/unit.pid)"` | остановите, затем `apk del freeunit freeunit-php85` |
| Сборка из исходников | `sudo kill "$(cat /usr/local/var/run/unit/unit.pid)"` | остановите, затем `sudo make uninstall` в дереве исходников (удаляет `unitd` и собранные модули; настройки и журналы остаются) |

Чтобы обновиться, сначала прочитайте
https://github.com/freeunitorg/freeunit/releases, затем используйте новый тег
образа, новые файлы `.deb` или новую сборку нового тега. Для Homebrew
выполните `brew upgrade freeunitorg/unit/unit freeunitorg/unit/unit-php`. Для
Alpine выполните `apk upgrade freeunit freeunit-php85`.

Документация: https://docs.freeunit.org/
