# Connecting to LumenHarmony

## MCP with Acuity.Auth

Use the host's existing connection first. For setup, add the Streamable HTTP endpoint in the host's MCP or connector settings, then sign in and approve access in the browser. Verify with `get_medbuilder_options` without starting a render.

| Setting | Value |
| --- | --- |
| **Display Name** | `LumenHarmony` (server key: `lumenharmony`) |
| **Transport** | Streamable HTTP (`stateless`, JSON responses) |
| **MCP Endpoint / Resource URI (`aud`)** | `https://lumenharmony-production.up.railway.app/mcp` |
| **Protected Resource Metadata (RFC 9728)** | `https://lumenharmony-production.up.railway.app/.well-known/oauth-protected-resource/mcp` |
| **Authorization Server (Issuer)** | `https://auth.acuity.institute/api/auth` |
| **OAuth Flow** | OAuth 2.1 Authorization Code + PKCE with Dynamic Client Registration |
| **Scopes** | `openid profile offline_access` |

The OAuth audience comes from the protected resource metadata. Use the advertised URL even when public catalogue pages have a different hostname. Keep credentials in the host's secure credential store. Never paste secrets in chat or write them into config files.

For Claude Code, the connection command is

```sh
claude mcp add --transport http lumenharmony https://lumenharmony-production.up.railway.app/mcp
```

For other clients use their native HTTP settings, or an approved MCP bridge if the client only supports stdio.

## Manual member access

If browser sign-in is unavailable and the client supports secret injection, the member can create a personal key in [Acuity.Auth](https://auth.acuity.institute/account#member-key). Configure it as a bearer token or `x-api-key` for this server only. The following example requires a client that expands environment variables securely.

```json
{
  "mcpServers": {
    "lumenharmony": {
      "url": "https://lumenharmony-production.up.railway.app/mcp",
      "headers": {
        "Authorization": "Bearer ${ACUITY_API_KEY}"
      }
    }
  }
}
```

OAuth sign-ins and `acy_` keys share the same per-member rate limit and MedBuilder hourly/daily build allowance.

## Read-only public catalogue

Use GET with broad, non-identifying search terms. REST uses `q` where MCP uses `query`. URL-encode parameters, use returned slugs, and check `items` and `total` before taking a result. Follow `offset` and `limit` when needed. Detail responses for a prayer include `paragraphs`. LumenHz returns the selection inside the search results.

- Full manifest (meditations, prayer metadata, LumenHz index, MedBuilder options):
  `GET https://lumenharmony.acuity.institute/manifest.json`
- Search guided meditations:
  `GET https://lumenharmony.acuity.institute/catalog/meditations?q=grounding&register=neutral&ending=awake&max_minutes=15`
- Single meditation detail:
  `GET https://lumenharmony.acuity.institute/catalog/meditations/<slug>`
- Search Prayers of Protection:
  `GET https://lumenharmony.acuity.institute/catalog/prayers?q=peace&theme=peace`
- Single prayer with full spoken text:
  `GET https://lumenharmony.acuity.institute/catalog/prayers/<slug>`
- Search LumenHz YouTube soundboard index:
  `GET https://lumenharmony.acuity.institute/catalog/lumenhz?intention=healing&hz=528`
- OpenAPI 3.1 schema & AI discovery:
  `GET https://lumenharmony.acuity.institute/openapi.json`
  `GET https://lumenharmony.acuity.institute/llms.txt`

For counts use `counts` in the current manifest. For a custom practice without connected tools, check `medbuilder.lengths` and `music_beds`, then give the listener their settings and the returned `medbuilder.studio_url`. The public catalogue cannot render an MP3.
