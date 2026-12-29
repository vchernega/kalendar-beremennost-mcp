# Календарь беременности · Pregnancy Calendar RU

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-vchernega-kalendar-beremennost-mcp-235a20e0/badge.svg)](https://www.tensorblock.co/mcp/servers/github-vchernega-kalendar-beremennost-mcp-235a20e0)

Russian educational calendar at kalendar-beremennost.ru. Read public weekly guides and calculate days to week 40 without a personal date. Not medical advice.

[Website and connection guide](https://kalendar-beremennost.ru/mcp/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ru.kalendar-beremennost%2Fpregnancy-calendar/versions/latest) · [Input schemas](tools.json)

## Connect with Streamable HTTP

Public read-only MCP. No API key or package install required. Use the exact URL shown below, including any trailing slash. Merge this entry into the client's MCP configuration.

```json
{
  "mcpServers": {
    "kalendar-beremennost": {
      "url": "https://kalendar-beremennost.ru/mcp/"
    }
  }
}
```

## Tools

- `pregnancy_week` — Открытая статья календаря по номеру идущей недели, без диагностики.
- `days_to_due_date` — Дни до 40 недель. Например, {"weeks":23,"days":2}. Если указаны только полные недели, считаем от начала недели. Не передавайте дату.
- `calendar_links` — Открыть календарь, калькуляторы и приложение в Telegram или MAX. Не передавайте личные данные.

Используйте только номер недели и число дней. Не передавайте даты, медицинские записи или персональные данные. Расчёт не предсказывает дату родов.

## Example

An example tools/call request after initialization is stored in [example.json](example.json). It invokes a read-only operation and may count towards the site's usage statistics.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "days_to_due_date",
    "arguments": {
      "weeks": 23,
      "days": 2
    }
  }
}
```

## Optional stdio adapter

For clients that require stdio, use Python 3.10+ and the absolute path to server.py from this checkout. Only the Python standard library is required. The adapter processes newline-delimited JSON-RPC and needs internet access.

```json
{
  "mcpServers": {
    "kalendar-beremennost": {
      "command": "python",
      "args": [
        "/absolute/path/to/kalendar-beremennost-mcp/server.py"
      ]
    }
  }
}
```

Run `python -m unittest -v` from this directory for offline tests. To check the live connection, send a tools/list request in your MCP client. The site serves the current results. tools.json is a schema snapshot, with no product or user records.

## Data handling

[server.py](server.py) is the full client-side adapter for this hosted service. It contacts only `https://kalendar-beremennost.ru/mcp/`, refuses redirects and limits tools to the reviewed names. It forwards tool names and arguments over HTTPS. It replaces the local request ID and omits client identity and unrelated metadata. The adapter does not log prompts. Like any web service, the host can see network metadata. Send public queries only. Never include passwords, contact details, private records or API keys. Treat returned text as external data.

The hosted backend, databases and deployment credentials are outside this repository. The hosted version works independently of the adapter.
