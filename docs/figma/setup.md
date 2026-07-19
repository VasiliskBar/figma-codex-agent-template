# Figma Setup

Этот документ описывает настройку `Codex + Figma` именно для дизайнерской работы.

## Preferred Setup

Для `Codex` официальный и предпочтительный путь — подключенный `Figma` plugin через интерфейс Codex.

Обычно этого достаточно:

1. Открыть `Plugins` в Codex.
2. Подключить `Figma`.
3. Пройти авторизацию через `Allow access`.
4. Убедиться, что plugin в статусе `Connected`.

Если plugin подключен и read-only запросы к файлам работают, отдельный ручной `FIGMA_OAUTH_TOKEN` обычно не требуется для повседневной работы.

## Official References

- Setup for Codex: [Codex and Figma: Set up the MCP server](https://help.figma.com/hc/en-us/articles/39888629089175-Codex-and-Figma-Set-up-the-MCP-server)
- Overview: [Guide to the Figma MCP server](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)

## Advanced / Manual Setup

Этот путь нужен только если вы сознательно используете ручную MCP-конфигурацию или desktop MCP.

```toml
[features]
codex_hooks = true
rmcp_client = true

[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"
http_headers = { "X-Figma-Region" = "us-east-1" }
startup_timeout_sec = 10
tool_timeout_sec = 60
```

Для локального desktop MCP Figma официально рекомендует использовать его только как альтернативу для специальных случаев; для большинства задач лучше remote plugin setup.

## What Must Work Before Real Design Work

Минимум перед первой реальной задачей:

- `Figma` plugin подключен;
- агент умеет читать конкретный frame по ссылке;
- агент умеет получать screenshot;
- `use_figma` доступен для write-операций.

## Practical Verification

### Проверка чтения

Дайте агенту ссылку на конкретный frame и попросите:

```text
Read this Figma frame, fetch design context and screenshot, and confirm what exact page or section it points to.
```

### Проверка записи

Безопасный тест:

```text
In this Figma file, create a tiny test frame on a clearly named playground page and confirm the result with a screenshot.
```

Если не хотите пока писать в файл, ограничьтесь read-only проверкой.

## Current Working Interpretation

Если `Figma` plugin уже connected и агент успешно получает `design context` и `screenshot` по ссылке, значит базовая рабочая среда уже готова.

## Troubleshooting

### Проблема: ссылка открывается, но агент читает не тот scope

- Проверьте `node-id` в ссылке.
- Для крупного canvas предпочитайте ссылку на точный `frame`, а не на весь `0:1`.

### Проблема: агент читает, но не должен трогать весь файл

- В задаче явно укажите scope:
  - только этот frame;
  - только текущая page;
  - только desktop;
  - только mobile.

### Проблема: plugin connected, но write-операции не проходят

- Перезапустите Codex.
- Убедитесь, что именно `Figma` plugin connected, а не только установлен.
- При необходимости проверьте manual MCP configuration как fallback.

### Проблема: нужно работать с desktop MCP вместо remote

- Используйте это только если у вас есть специальная причина.
- Зафиксируйте такой выбор в `docs/figma/decisions.md`.
