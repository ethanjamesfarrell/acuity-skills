# Manual API Key (`acy_`) & Public REST Fallback

Use this guide only if your MCP client cannot complete OAuth 2.1 browser sign-in with `https://auth.acuity.institute/api/auth`, or if you want unauthenticated read-only access to the hosted library manifest.

## 1. Free Acuity Member API Key (`acy_`)

1. Sign in at `https://auth.acuity.institute/account#member-key`.
2. Generate your personal `acy_...` key (shown once; keep it private).
3. Pass it as `Authorization: Bearer acy_...` or `x-api-key: acy_...` to `https://lumenharmony-production.up.railway.app/mcp`.

Example JSON config for clients using headers:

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

## 2. Public Catalog REST API (No Authentication Required)

All cleared library metadata is publicly readable with CORS enabled:

- Full manifest (155 meditations, 102 prayers metadata, LumenHz index, MedBuilder options):
  `GET https://lumenharmony-production.up.railway.app/manifest.json`
- Search guided meditations:
  `GET https://lumenharmony-production.up.railway.app/catalog/meditations?q=grounding&register=neutral&ending=awake&max_minutes=15`
- Single meditation detail:
  `GET https://lumenharmony-production.up.railway.app/catalog/meditations/<slug>`
- Search Prayers of Protection:
  `GET https://lumenharmony-production.up.railway.app/catalog/prayers?q=peace&theme=peace`
- Single prayer with full spoken text:
  `GET https://lumenharmony-production.up.railway.app/catalog/prayers/<slug>`
- Search LumenHz YouTube soundboard index:
  `GET https://lumenharmony-production.up.railway.app/catalog/lumenhz?intention=healing&hz=528`
- OpenAPI 3.1 schema & AI discovery:
  `GET https://lumenharmony-production.up.railway.app/openapi.json`
  `GET https://lumenharmony-production.up.railway.app/llms.txt`
