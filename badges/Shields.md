# Шпаргалка: Shields.io

> Сервис не нужно устанавливать: бейджи генерируются по URL. Разделы про ОС ниже касаются только необязательного self-hosting. Всё, что не удалось проверить, помечено `⚠️ проверить в документации`.

## 1. Что это и зачем

Shields.io отдаёт SVG-бейджи («значки») по URL: версия пакета, статус CI, лицензия, число звёзд и т. д. Их вставляют в `README.md`, документацию и на сайты. Не стоит использовать для сложных графиков и метрик, где нужны реальные дашборды. Альтернативы: badgen.net, нативные бейджи GitHub Actions (`.../badge.svg`).

## 2. Установка

**Для обычного использования установка не нужна**: достаточно браузера и Markdown.

Self-hosting нужен редко (лимиты API, закрытая сеть):

| ОС | Рекомендуемый способ | Альтернатива |
|---|---|---|
| Windows 10/11 | Docker Desktop (`winget install Docker.DockerDesktop`) | WSL2 + Node.js |
| macOS (Intel / Apple Silicon) | Docker Desktop (`brew install --cask docker`) | Node.js (`brew install node`) |
| Ubuntu/Debian | `sudo apt install docker.io` | Node.js из NodeSource / nvm |
| Arch | `sudo pacman -S docker` | `sudo pacman -S nodejs npm` |

```bash
# Запуск self-hosted образа ⚠️ проверить имя образа и порт в README репозитория
docker run --rm -p 8080:80 shieldsio/shields:next

# Проверка
curl -I http://localhost:8080/badge/test-ok-green

# Удаление
docker rmi shieldsio/shields:next
```

PATH настраивать не нужно. После установки Docker на Linux:

```bash
sudo systemctl enable --now docker
# Работа без sudo (затем перелогиниться)
sudo usermod -aG docker $USER
```

## 3. Особенности и подводные камни

- **Публичный сервис** работает одинаково на всех ОС. Различия только у self-hosting.
- **Кэширование**: бейдж обновляется не мгновенно. GitHub (прокси camo) и браузеры кэшируют картинки. Подождите или добавьте `?cacheSeconds=...` (сервис ограничивает минимум).
- **Лимиты API**: у self-hosted инстанса анонимные запросы к GitHub быстро упираются в rate limit. Нужен токен ⚠️ проверить имя переменной (`GH_TOKEN`).
- **Apple Silicon**: если у образа нет arm64-версии, добавьте `--platform linux/amd64`.
- **Windows**: Docker требует WSL2/Hyper-V; включите виртуализацию в BIOS.
- **Спецсимволы в URL**: `-`, `_` и пробелы имеют особый смысл (см. ниже).

## 4. Быстрый старт

```markdown
![License](https://img.shields.io/badge/license-MIT-blue)
![Stars](https://img.shields.io/github/stars/badges/shields?style=social)
```

Кликабельный бейдж:

```markdown
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
```

## 5. Основной синтаксис

### Статический бейдж

`https://img.shields.io/badge/<LABEL>-<MESSAGE>-<COLOR>`

| Элемент | Что делает | Пример |
|---|---|---|
| `-` | Разделитель частей | `badge/build-passing-green` |
| `--` | Литеральный дефис | `badge/made--with-love-red` |
| `_` или `%20` | Пробел | `badge/hello_world-ok-blue` |
| `__` | Литеральное подчёркивание | `badge/snake__case-ok-blue` |
| Только message | Без label | `badge/-just_message-blue` ⚠️ проверить |

### Популярные сервисы

| Что | Путь | Пример |
|---|---|---|
| GitHub звёзды | `/github/stars/<user>/<repo>` | `/github/stars/badges/shields` |
| GitHub лицензия | `/github/license/<user>/<repo>` | `/github/license/badges/shields` |
| Последний релиз | `/github/v/release/<user>/<repo>` | `/github/v/release/badges/shields` |
| Последний коммит | `/github/last-commit/<user>/<repo>` | `/github/last-commit/badges/shields` |
| Открытые issues | `/github/issues/<user>/<repo>` | `/github/issues/badges/shields` |
| GitHub Actions | `/github/actions/workflow/status/<user>/<repo>/<file>.yml` | `.../badges/shields/main.yml` ⚠️ проверить |
| npm версия | `/npm/v/<package>` | `/npm/v/express` |
| npm загрузки | `/npm/dm/<package>` | `/npm/dm/express` |
| PyPI версия | `/pypi/v/<package>` | `/pypi/v/requests` |
| Версии Python | `/pypi/pyversions/<package>` | `/pypi/pyversions/requests` |
| Docker pulls | `/docker/pulls/<user>/<image>` | `/docker/pulls/library/nginx` |

### Параметры запроса (после `?`, склеиваются через `&`)

| Параметр | Что делает | Пример |
|---|---|---|
| `style` | `flat`, `flat-square`, `plastic`, `for-the-badge`, `social` | `?style=for-the-badge` |
| `label` | Заменяет левый текст | `?label=версия` |
| `color` | Цвет правой части | `?color=orange` |
| `labelColor` | Цвет левой части | `?labelColor=555` |
| `logo` | Иконка из Simple Icons | `?logo=python` |
| `logoColor` | Цвет иконки | `?logo=github&logoColor=white` |
| `logoSize` | `auto` для широких логотипов | `?logoSize=auto` |
| `cacheSeconds` | Время кэша | `?cacheSeconds=3600` |

**Цвета:** `brightgreen`, `green`, `yellowgreen`, `yellow`, `orange`, `red`, `blue`, `lightgrey`, а также hex без `#` (`ff69b4`).

### Динамические и endpoint-бейджи

| Тип | Путь | Что делает |
|---|---|---|
| Endpoint | `/endpoint?url=<URL_JSON>` | Читает JSON с вашего сервера |
| Dynamic JSON | `/badge/dynamic/json?url=...&query=$.version&label=v` | Берёт поле из JSON по JSONPath |

Формат JSON для endpoint:

```json
{ "schemaVersion": 1, "label": "build", "message": "passing", "color": "green" }
```

URL в параметрах нужно URL-кодировать. ⚠️ проверить варианты `/xml`, `/yaml`, `/toml` в документации.

## 6. Конфигурация

Для публичного сервиса конфигурации нет. Для self-hosting настройки лежат в каталоге `config/` репозитория (`local.yml`) или задаются переменными окружения ⚠️ проверить точные имена в `doc/server-secrets.md`. Минимально нужен токен GitHub:

```bash
docker run --rm -p 8080:80 -e GH_TOKEN=ghp_xxx shieldsio/shields:next
```

> ⚠️ Никогда не коммитьте токены в репозиторий.

## 7. Полезные приёмы

1. Генератор на сайте shields.io — быстрый способ подобрать URL.
2. Единый стиль: добавляйте ко всем бейджам `?style=flat-square`.
3. Названия логотипов берите с simpleicons.org (`logo=docker`, `logo=rust`).
4. Кликабельный бейдж: `[![alt](img-url)](link)`.
5. Свой логотип можно передать как base64 data URI в `logo=` ⚠️ проверить ограничения размера.
6. Не перегружайте README: 4–6 бейджей достаточно.
7. Для приватных репозиториев бейджи GitHub не работают: используйте endpoint или self-hosting.
8. В HTML: `<img src="..." alt="...">`, в reStructuredText: `.. image:: URL`.
9. Для сложной динамики держите JSON на GitHub Pages и подключайте через `/endpoint`.

## 8. Частые ошибки

| Ошибка | Причина | Решение |
|---|---|---|
| Бейдж «invalid» | Неверный путь или параметры | Сверить путь в каталоге сервисов |
| «repo not found» | Опечатка или приватный репозиторий | Проверить `user/repo` и публичность |
| «inaccessible» | Сервис-источник недоступен | Подождать, повторить |
| Бейдж не обновляется | Кэш GitHub/браузера | Подождать, жёстко обновить страницу |
| Дефис исчез из текста | `-` — разделитель | Писать `--` |
| Пробелы ломают Markdown | Пробел в URL | Использовать `_` или `%20` |
| Старый путь GH Actions не работает | Формат изменился | Использовать `/github/actions/workflow/status/...` |
| Rate limit у self-hosted | Нет токена GitHub | Добавить токен через переменную окружения |

## 9. Ссылки

- Сайт и генератор: https://shields.io/
- Репозиторий: https://github.com/badges/shields
- Simple Icons: https://simpleicons.org/

> ⚠️ Сервис активно развивается: пути некоторых бейджей меняются, сверяйтесь со списком на shields.io.
