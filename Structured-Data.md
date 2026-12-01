# 🏷️ Structured data

`ArticleSchema`, `ProductSchema`, and `BreadcrumbListSchema` build Schema.org JSON-LD.

```typescript
import { ArticleSchema } from '@rumenx/seo';

const article = new ArticleSchema()
  .setHeadline('Complete Guide to SEO')
  .setDescription('Learn everything about SEO optimization')
  .setAuthor('Rumen Damyanov')
  .setDatePublished(new Date());

const jsonLd = article.toJsonLd();
const scriptTag = article.toScriptTag();
```

Put `scriptTag` in the document head. The schema classes do not crawl a page. You pass the fields yourself.
