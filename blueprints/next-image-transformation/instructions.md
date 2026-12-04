# Next Image Transformation

Deploy, then use the generated domain as your image optimization API — a drop-in replacement for Vercel's Next.js Image Optimization, backed by the bundled imgproxy service.

- Health check: `GET /health`
- Transform an image: `/image/<full-image-url>?width=500&height=300&quality=80` — supported parameters are `width`, `height` and `quality`.

By default `ALLOWED_REMOTE_DOMAINS` is `*`, so images from any remote domain are allowed; restrict it in the compose file's environment (comma-separated domains) for production use. There is no web UI and no account to create.
