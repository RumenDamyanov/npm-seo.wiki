# 🤖 AI

These names are used when a provider config omits `model`.

| Provider | Default |
| --- | --- |
| OpenAI | `gpt-5.4-mini` |
| Anthropic | `claude-haiku-4-5` |
| Google | `gemini-3.5-flash-lite` |
| xAI | `grok-4.6` |
| Ollama | the `model` you set on the provider config |

Older ids still work when you set them.

```typescript
import { AiProviderFactory } from '@rumenx/seo';

const factory = new AiProviderFactory({
  primary: {
    provider: 'openai',
    config: {
      apiKey: process.env.OPENAI_API_KEY ?? '',
      model: 'gpt-5.4-mini',
    },
  },
  fallbacks: [
    {
      provider: 'xai',
      config: {
        apiKey: process.env.XAI_API_KEY ?? '',
        model: 'grok-4.6',
      },
    },
  ],
});
```

`AiSeoAnalyzer` uses a provider to suggest titles and descriptions. Analysis of HTML does not require it.

xAI requests go to `https://api.x.ai/v1`.
