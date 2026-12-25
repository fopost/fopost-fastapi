# Changelog

## 0.3.0 - 2026-12-25

- Requires `fopost>=0.4,<0.5`, whose `Platform` list covers every network the API serves,
  LinkedIn Pages included.
- **Breaking:** removed `article_router` and `ArticleCallback`, the receiver for the retired
  Website blog target. The API no longer sends `article.published`; articles are ordinary posts.

## 0.2.0 - 2026-10-18

- `article_router(secret, on_article_published)`: receive `article.published` deliveries from a
  Website blog target, verified through `fopost.webhooks.verify`; 401 on a bad signature,
  `{"ok": true}` for `article.test`, a returned URL echoed as `{"url": ...}`.
- The parent floor is now `fopost>=0.3`, which carries `client.blog` and the webhook verifier.
