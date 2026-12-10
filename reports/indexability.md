# Indexability Audit

- Site: `local`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 6 |
| WORTHY | 0 |
| FIX-FIRST | 0 |
| NOT-INDEXABLE | 6 |
| Hard failures | 6 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 70 | NOT-INDEXABLE | robots_meta, sitemap, title, meta_description, structured_data |
| `/2017/03/` | 60 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, meta_description, structured_data |
| `/2017/03/09/hello-world/` | 70 | NOT-INDEXABLE | robots_meta, sitemap, word_count, meta_description, structured_data |
| `/author/admin/` | 60 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, meta_description, structured_data |
| `/category/uncategorized/` | 60 | NOT-INDEXABLE | robots_meta, canonical, sitemap, word_count, meta_description, structured_data |
| `/sample-page/` | 70 | NOT-INDEXABLE | robots_meta, sitemap, word_count, meta_description, structured_data |
