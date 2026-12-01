# ⚡ Quick Start

`SeoManager.analyze()` is synchronous. It returns the analysis, the recommendations, and a score.

```typescript
import { SeoManager } from '@rumenx/seo';

const seo = new SeoManager({
  baseUrl: 'https://example.com',
});

const result = seo.analyze(`
  <article>
    <h1>Complete Guide to SEO</h1>
    <p>Your blog post content.</p>
  </article>
`);

console.log(result.score.overall);
console.log(result.recommendations);
```

`ContentAnalyzer` is the lower-level parser. Use it when you only need keywords, headings, links, and images.

Pass `{ fast: true }` as the third argument of `analyze()` when you want the faster pass.
