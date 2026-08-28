# DeepSeek Harness

[English](README.md) | [中文](README.zh.md) | Русский

DeepSeek Harness (`dsh`) — это опенсорсный агентный харнесс (agent harness), разработанный компанией [DeepSeek AI](https://deepseek.com).

Он построен на архитектуре **«всё — это плагин»** и работает на [Cordis](https://github.com/cordiverse/cordis), чей дизайн описан в статье [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512).

Документация: [https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

## Предварительная версия для разработчиков

DeepSeek Harness находится в стадии _developer preview_ и быстро развивается. **БУДУТ ИЗМЕНЕНИЯ, НАРУШАЮЩИЕ СОВМЕСТИМОСТЬ.**

Перед запуском проекта ознакомьтесь с [уведомлением о безопасности](SAFETY.md).

## Запуск

### Запуск через `npm`

Установите `Node.js`, затем выполните:

```sh
npx @deepseek-ai/dsh web
```

По умолчанию команда запускает Web UI по адресу `http://127.0.0.1:3080` и открывает его в браузере по умолчанию при локальном запуске. При запуске через SSH выводится только URL хоста, поскольку локальный форвардинг-адрес принадлежит SSH-клиенту или редактору. Передайте `--no-open`, чтобы запустить сервер без открытия браузера. См. [руководство по Web UI](docs/user/guide/index.md).

### Запуск из исходников

Чтобы запустить проект из клонированного репозитория:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` готовит артефакты репозитория. `pnpm dsh web` использует уже собранные артефакты без пересборки.

## Сообщество и поддержка

- Отправляйте отзывы и сообщения об ошибках через [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Добавьте тему [`dsh-plugin`](https://github.com/topics/dsh-plugin) к репозиторию своего плагина, чтобы его было проще найти.
- Присоединяйтесь к сообществу <a href="https://discord.gg/Ycq5dCaS4">DeepSeek Harness в Discord</a>.

## Участие в разработке

См. [CONTRIBUTING.md](CONTRIBUTING.md).

## Разработка

Начните с [руководства по разработке](docs/development.md) и [документации по архитектуре](docs/architecture.md).

Для агентов: следуйте [AGENTS.md](AGENTS.md).

## Лицензия

[MIT](LICENSE)

Сторонние зависимости и их лицензии перечислены в [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
