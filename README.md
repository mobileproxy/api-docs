# MobileProxy.Space API Specification

[![CI](https://github.com/mobileproxy/api-docs/actions/workflows/ci.yml/badge.svg)](https://github.com/mobileproxy/api-docs/actions/workflows/ci.yml)

OpenAPI 3.1 specification for the [MobileProxy.Space](https://mobileproxy.space) API.

## Live Documentation

**[→ View Interactive API Docs](https://mobileproxy.github.io/api-docs/)**

Powered by [Redoc](https://redocly.com/redoc) — auto-deployed from this repo via GitHub Pages.

## Files

- `openapi.yaml` — the full API specification

## Usage

### View locally

```bash
npx @redocly/cli preview openapi.yaml
```

Opens interactive docs at `http://localhost:8080`.

### Validate

```bash
npx @redocly/cli lint openapi.yaml
```

### Generate SDK

```bash
npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml \
  -g go \
  -o ./go-sdk
```

Supports 50+ languages: Go, Java, Ruby, C#, Kotlin, Swift, Rust, and more.

## SDKs

Official SDKs (manually maintained for best quality):

- **PHP**: `composer require mobirox/mobileproxy-sdk` — [GitHub](https://github.com/mobileproxy/php-sdk)
- **Node.js**: `npm install @mobileproxy/sdk` — [GitHub](https://github.com/mobileproxy/node-sdk)
- **Python**: `pip install mobileproxy-sdk` — [GitHub](https://github.com/mobileproxy/python-sdk)

## Links

- [API Dashboard](https://mobileproxy.space/en/user.html)
- [Website](https://mobileproxy.space)
- [Chrome Extension](https://chromewebstore.google.com/detail/mobile-proxy-manager/lhbdhjhflkejgkkhlgacbaogbaaollac)

## License

MIT
