# Шпаргалка: Badgen (badgen.net)

> Сервис не нужно устанавливать: бейджи генерируются по URL. Раздел про ОС касается только необязательного self-hosting. Информация сверена с badgen.net/help, badgen.net/llms.txt и badgen.net/badges.md. Всё, что проверить не удалось, помечено `⚠️ проверить в документации`.

## 1. Что это и зачем

Badgen — быстрый сервис генерации SVG-бейджей по URL (версия пакета, звёзды, статус CI, лицензия и т. д.), работает на Vercel. Бейджи вставляют в `README.md`, документацию и на сайты. Не подходит для сложных дашбордов и графиков. Альтернативы: shields.io (больше сервисов и стилей), нативные бейджи GitHub Actions.

Отличия от Shields.io:

- другой формат статического бейджа: `/badge/:subject/:status/:color` (параметры через `/`, а не через `-`);
- есть **memo-бейджи** (обновляются `PUT`-запросом) и `/https`-эндпоинты;
- меньше сервисов и стилей: два варианта оформления, «classic» (`badgen.net`) и «flat» (`flat.badgen.net`).

## 2. Установка

**Для обычного использования установка не нужна**: достаточно браузера и Markdown.

Self-hosting нужен редко. Исходники: https://github.com/badgen/badgen.net. ⚠️ Официального Docker-образа и инструкции по self-hosting я не нашёл, проверьте README репозитория. Для запуска исходников нужен Node.js.

| ОС | Установка Node.js | Git |
|---|---|---|
| Windows 10/11 | `winget install OpenJS.NodeJS.LTS` | `winget install Git.Git` |
| macOS (Intel / Apple Silicon) | `brew install node` | `brew install git` |
| Ubuntu/Debian | `sudo apt install nodejs npm git` | (см. левый столбец) |
| Arch | `sudo pacman -S nodejs npm git` | (см. левый столбец) |

```bash
# Клонирование и запуск ⚠️ проверить команды и версию Node.js в README репозитория
git clone https://github.com/badgen/badgen.net.git
cd badgen.net
npm install
npm run dev

# Проверка установки инструментов
node --version
npm --version

# Удаление (⚠️ rm -rf необратимо: проверьте путь перед запуском)
cd .. && rm -rf badgen.net
```

На Windows (PowerShell) удаление: `Remove-Item -Recurse -Force badgen.net`.

PATH настраивать не нужно. Версии Node.js в репозитории могут быть закреплены: сверьтесь с `package.json`.

## 3. Особенности и подводные камни

- **Публичный сервис** работает одинаково на всех ОС. Различия только у self-hosting.
- **Кэширование**: live-бейджи кэшируются CDN и клиентами. Параметр `cache` принимает минимум **300 секунд** (5 минут). GitHub дополнительно кэширует картинки через прокси.
- **Пробелы и спецсимволы** в URL нужно кодировать (`%20`), иначе Markdown сломается.
- **Нет приватных данных**: бейджи берут информацию из публичных API. Для приватных репозиториев используйте `/https`, `/memo` или self-hosting.
- **Часть сервисов устарела**: Code Climate отмечен как discontinued (заменён на Qlty), Travis CI и RunKit-эндпоинты могут не работать ⚠️ проверить.
- **Windows**: в PowerShell символы `&`, `?` в URL нужно брать в кавычки.
- **Apple Silicon / Arch / Linux**: специфичных проблем не обнаружено, при сборке из исходников ориентируйтесь на версию Node.js из репозитория.

## 4. Быстрый старт

Вставьте в `README.md`:

```markdown
![License](https://badgen.net/badge/license/MIT/blue)
![Stars](https://badgen.net/github/stars/micromatch/micromatch)
![npm](https://badgen.net/npm/v/express)
```

Кликабельный бейдж:

```markdown
[![License](https://badgen.net/badge/license/MIT/blue)](LICENSE)
```

## 5. Основной синтаксис

### Статический бейдж

`https://badgen.net/badge/:subject/:status/:color?icon=:icon&label=:label`

Вариант `/static/...` ведёт себя так же, цвет необязателен: `https://badgen.net/static/license/MIT/blue`.

| Элемент | Что делает | Пример |
|---|---|---|
| `:subject` | Левый текст | `/badge/swift/4.2/orange` |
| `:status` | Правый текст | `/badge/license/MIT/blue` |
| `:color` | Цвет правой части (имя или hex без `#`) | `/static/code%20style/standard/f2a` |
| `%20` | Пробел | `/static/chat/on%20gitter/cyan` |
| Unicode | Допустим в тексте | `/static/stars/★★★★☆` |

### Параметры запроса (после `?`, склеиваются через `&`)

| Параметр | Что делает | Пример |
|---|---|---|
| `color` | Переопределяет цвет | `/npm/dm/express?color=pink` |
| `labelColor` | Цвет левой части | `/npm/dm/express?labelColor=pink` |
| `label` | Заменяет левый текст | `?label=container` |
| `icon` | Встроенная иконка или любая из Simple Icons (по slug), либо URL внешнего SVG | `?icon=docker` |
| `list` | `list=\|` заменяет `,` на `\|` в статусе | `/badge/platform/ios,macos,tvos?list=\|` |
| `scale` | Масштаб бейджа | `?icon=docker&scale=2` |
| `cache` | Время кэша в секундах, минимум 300 | `/npm/dm/express?cache=600` |

**Встроенные цвета:** `blue`, `cyan`, `green`, `yellow`, `orange`, `red`, `pink`, `purple`, `grey`, `black`. Также принимается hex-код.

**Встроенные иконки** (примеры): `github`, `gitlab`, `npm`, `docker`, `pypi`, `discord`, `telegram`, `typescript`, `terraform`, `windows`, `apple`. Остальные берутся из Simple Icons по имени.

### Популярные live-бейджи

| Что | Путь | Пример |
|---|---|---|
| GitHub звёзды | `/github/stars/:owner/:repo` | `/github/stars/micromatch/micromatch` |
| GitHub лицензия | `/github/license/:owner/:repo` | `/github/license/micromatch/micromatch` |
| Последний релиз | `/github/release/:owner/:repo` | `/github/release/babel/babel` |
| Последний stable-релиз | `/github/release/:owner/:repo/stable` | `/github/release/babel/babel/stable` |
| Последний коммит | `/github/last-commit/:owner/:repo` | `/github/last-commit/micromatch/micromatch` |
| Открытые issues | `/github/open-issues/:owner/:repo` | `/github/open-issues/micromatch/micromatch` |
| Статус проверок GitHub | `/github/checks/:owner/:repo` | `/github/checks/nodejs/node` |
| Форки | `/github/forks/:owner/:repo` | `/github/forks/micromatch/micromatch` |
| npm версия | `/npm/v/:package` | `/npm/v/express` |
| npm загрузки | `/npm/dm/:package` (также `dw`, `dy`, `dt`) | `/npm/dm/express` |
| npm лицензия / Node | `/npm/license/:package`, `/npm/node/:package` | `/npm/node/next` |
| PyPI версия | `/pypi/v/:package` | `/pypi/v/pip` |
| Версия Python | `/pypi/python/:package` | `/pypi/python/black` |
| Docker pulls | `/docker/pulls/:scope/:name` | `/docker/pulls/library/ubuntu` |
| Docker размер | `/docker/size/:scope/:name/:tag` | `/docker/size/library/ubuntu` |
| Crates.io версия | `/crates/v/:crate` | `/crates/v/regex` |
| Homebrew версия | `/homebrew/v/:formula` | `/homebrew/v/fish` |
| winget версия | `/winget/v/:id` | `/winget/v/aria2.aria2` |
| VS Marketplace | `/vs-marketplace/v/:id` | `/vs-marketplace/v/vscodevim.vim` |
| Размер бандла | `/bundlephobia/minzip/:package` | `/bundlephobia/minzip/react` |
| Покрытие Codecov | `/codecov/github/:owner/:repo` | `/codecov/github/babel/babel` |
| Discord участники | `/discord/members/:id` | `/discord/members/reactiflux` |

Также есть GitLab (`/gitlab/...`), Codeberg (`/codeberg/...`), NuGet, Packagist, RubyGems, Maven, Snyk, Dependabot, Reddit, Mastodon и др. Полный список: https://badgen.net/help.

### Динамические бейджи

| Тип | Путь | Что делает |
|---|---|---|
| HTTPS endpoint | `/https/<host>/<path>` | Читает JSON с вашего сервера |
| Memo | `/memo/:key` | Показывает бейдж, обновляемый через `PUT` |

Формат JSON для `/https`:

```json
{ "subject": "hello", "status": "world", "color": "blue" }
```

Для эндпоинта `https://example.com/api/status` бейдж будет `https://badgen.net/https/example.com/api/status`.

### Memo-бейдж (обновление из CI/cron)

```bash
curl -X PUT https://badgen.net/memo/my-key/deploy/ok/green \
     -H "Authorization: Bearer <YOUR_SECRET_TOKEN>"
```

Токен: любая секретная строка; после создания бейдж привязан к ней. Без обновлений бейдж **удаляется через 32 дня**, поэтому обновляйте его хотя бы раз в месяц.

## 6. Конфигурация

У публичного сервиса конфигурации нет: всё задаётся в URL. Для self-hosting настройки (например, токены GitHub и других API) ⚠️ проверить в README репозитория.

Единый стиль легко получить, выбрав домен: `https://badgen.net` (classic) или `https://flat.badgen.net` (flat).

```markdown
![npm](https://flat.badgen.net/npm/v/express)
```

> ⚠️ Никогда не вставляйте секреты (токены, API-ключи) в URL бейджей в публичных README. Исключение: монитор-специфичные ключи Uptime Robot, и то после проверки прав ключа.

## 7. Полезные приёмы

1. Страница https://badgen.net/help содержит генератор и список всех сервисов.
2. Единый стиль: используйте `flat.badgen.net` для всех бейджей.
3. Иконки: любой slug из Simple Icons, например `?icon=rust`.
4. Список значений: `?list=|` превращает `ios,macos` в `ios|macos`.
5. Бейдж можно сделать крупнее через `?scale=1.5`.
6. Для CI используйте memo-бейдж: шаг `curl -X PUT` в конце пайплайна.
7. Для своих данных держите JSON на любом HTTPS-хостинге и подключайте через `/https`.
8. Для ветки или тега добавляйте ref в путь: `/github/commits/micromatch/micromatch/gh-pages`.
9. Фильтр issues по метке: `/github/label-issues/nodejs/node/help%20wanted/open`.
10. Для LLM и скриптов у сервиса есть краткая справка: https://badgen.net/llms.txt.

## 8. Частые ошибки

| Ошибка | Причина | Решение |
|---|---|---|
| Бейдж показывает ошибку / «unknown» | Неверный путь, пакет или репозиторий | Сверить путь по https://badgen.net/help |
| Бейдж не обновляется | Кэш CDN/GitHub, минимум `cache` 300 с | Подождать, жёстко обновить страницу |
| Markdown не отображает бейдж | Пробел или спецсимвол в URL | Заменить пробел на `%20` |
| Левый текст не меняется | Используется путь без `label` | Добавить `?label=...` |
| В PowerShell «обрезается» URL | `&` воспринимается как оператор | Взять URL в кавычки |
| Memo-бейдж исчез | Не обновлялся 32 дня | Настроить регулярный `PUT` в CI/cron |
| `PUT` в memo отклонён | Другой токен, чем при создании | Использовать исходный токен или новый `key` |
| Бейдж Code Climate не работает | Сервис закрыт | Перейти на Qlty |
| Бейдж для приватного репо пустой | Нет доступа к данным | Использовать `/https` или `/memo` |

## 9. Ссылки

- Сайт и справка: https://badgen.net/ (генераторы: https://badgen.net/help)
- Список бейджей в Markdown: https://badgen.net/badges.md
- Краткая справка для LLM: https://badgen.net/llms.txt
- Репозиторий: https://github.com/badgen/badgen.net
- Simple Icons: https://simpleicons.org/

> ⚠️ Список поддерживаемых сервисов меняется: некоторые (Code Climate, Travis, RunKit) помечены как устаревшие или могут не работать. Сверяйтесь со справкой на badgen.net.
