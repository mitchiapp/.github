# Build with Mitchi

[Mitchi](https://mitchi.app) helps teams plan, review and publish social posts. Connect an assistant or build a workflow that saves a draft for your team to review in Mitchi.

## Developer projects

| Project | Where to start |
| --- | --- |
| [Mitchi MCP](https://github.com/mitchiapp/mitchi-mcp) | Connect to our hosted server with OAuth. See the [MCP Registry entry](https://registry.modelcontextprotocol.io/?q=io.github.mitchiapp%2Fmitchi). |
| [Assistant plugin](https://github.com/mitchiapp/mitchi-plugin) | Add the posting skill to [Grok Bot](https://grok-bot.directory/apps/mitchi), Claude Code, OpenClaw, Hermes Agent or Rakazo. |
| [REST API examples](https://github.com/mitchiapp/mitchi-api-examples) | List channels, create a private draft and validate it with Node.js, Python or curl. |
| [n8n node](https://github.com/mitchiapp/n8n-nodes-mitchi) | Install the [community package](https://github.com/mitchiapp/n8n-nodes-mitchi/releases/latest) on your own n8n instance. |
| [Workflow templates](https://github.com/mitchiapp/mitchi-workflows) | Import a workspace check or draft workflow into n8n or Make. |
| [Mitchi Records](https://github.com/mitchiapp/mitchi-records) | Turn approved Notion pages, Airtable records and Asana tasks into linked drafts on your own server. |

[Integration guides](https://mitchi.app/integrations) · [API reference](https://publisher.mitchi.app/v1/docs) · [OpenAPI](https://publisher.mitchi.app/v1/openapi.json)

## Try a read-only request

In a workspace you own, open [API & MCP](https://web.mitchi.app/account/connections) and create a **REST API** key with **Read workspace**. Store the key in the `MITCHI_REST_KEY` environment variable, then list up to ten connected channels.

```sh
printf 'Authorization: Bearer %s\n' "$MITCHI_REST_KEY" | \
  curl -q --fail --silent --show-error --header @- \
    'https://publisher.mitchi.app/v1/channels?limit=10'
```

Grant **Manage drafts** when you want to save posts. Add **Publish posts** only when your workflow needs to schedule or publish.

[About Mitchi](https://mitchi.app/about) · [hello@mitchi.app](mailto:hello@mitchi.app)
