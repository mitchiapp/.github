# Build with Mitchi

[Mitchi](https://mitchi.app) helps teams plan, review and publish social posts. Connect an assistant or build a workflow that saves a draft for your team to review in Mitchi.

| Start here | What you can do |
| --- | --- |
| [Mitchi plugin](https://github.com/mitchiapp/mitchi-plugin) | Add the posting skill to [Grok Bot](https://grok-bot.directory/apps/mitchi) or connect a [compatible MCP client](https://mitchi.app/features/social-media-mcp). |
| [REST API](https://publisher.mitchi.app/v1/docs) | Create drafts, schedule approved posts and check delivery for each channel. [OpenAPI specification](https://publisher.mitchi.app/v1/openapi.json) |
| [Integration guides](https://mitchi.app/integrations) | Connect Zapier, Make, n8n and other tools to your publishing workflow. |

## Try a read-only request

In a workspace you own, open [API & MCP](https://web.mitchi.app/account/connections) and create a **REST API** key with **Read workspace**. Store the key in the `MITCHI_REST_KEY` environment variable, then list up to ten connected channels.

```sh
curl --fail --silent --show-error \
  -H "Authorization: Bearer $MITCHI_REST_KEY" \
  'https://publisher.mitchi.app/v1/channels?limit=10'
```

Grant **Manage drafts** when you want to save posts. Add **Publish posts** only when your workflow needs to schedule or publish.

[About Mitchi](https://mitchi.app/about) · [hello@mitchi.app](mailto:hello@mitchi.app)
