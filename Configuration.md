# ⚙️ Configuration

`SeoConfig.mode` is `'ai'`, `'manual'`, or `'hybrid'`. The AI provider lives under `ai`, not a top-level `aiProvider` string.

```typescript
const seo = new SeoManager({
  baseUrl: 'https://example.com',
  mode: 'hybrid',
  ai: {
    provider: 'openai',
    apiKey: process.env.OPENAI_API_KEY,
    model: 'gpt-5.4-mini',
  },
  validation: {
    enabled: true,
    strict: true,
  },
  cache: {
    enabled: true,
    ttl: 3600,
  },
});
```

`ai.provider` on `SeoConfig` is `openai`, `anthropic`, `google`, or `ollama`. xAI is constructed through `XAiProvider` or `AiProviderFactory`. See [AI](AI-Integration).
