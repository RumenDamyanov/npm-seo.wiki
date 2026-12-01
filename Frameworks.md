# 🧩 Frameworks

`ExpressSeo`, `NextSeo`, and `FastifySeo` wrap `SeoManager`.

```typescript
import express from 'express';
import { ExpressSeo } from '@rumenx/seo';

const seo = new ExpressSeo({ baseUrl: 'https://example.com' });
const app = express();

app.use(express.json());
app.post('/seo/analyze', seo.createAnalysisHandler());
```

The handler reads `content` from the JSON body and returns the same result as `SeoManager.analyze()`. That call is synchronous.

`NextSeo` and `FastifySeo` take the same `SeoConfig`.
