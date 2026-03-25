# Dev Environment Setup (No Docker)

Fast local development setup without Docker overhead. Native tools, instant hot reload, minimal RAM usage.

[Why I stopped using Docker for local dev →](https://dev.to/0012303/why-i-stopped-using-docker-for-local-development-2al1)

## Quick Setup (macOS)

```bash
# Install mise for version management
curl https://mise.run | sh

# Install tools
mise install python@3.12 node@20

# Install databases natively
brew install postgresql@16 redis
brew services start postgresql@16
brew services start redis
```

## mise Configuration

```toml
# .mise.toml — pin exact versions for your team
[tools]
python = "3.12"
node = "20"

[env]
DATABASE_URL = "postgresql://localhost/myapp_dev"
REDIS_URL = "redis://localhost:6379"
```

## When to Still Use Docker

Keep `docker-compose.yml` for heavy services only:

```yaml
services:
  elasticsearch:
    image: elasticsearch:8.12.0
    ports: ["9200:9200"]
  kafka:
    image: confluentinc/cp-kafka:7.5.0
    ports: ["9092:9092"]
```

## Performance Comparison

| Task | Docker | Native |
|------|--------|--------|
| Start env | 45s | 2s |
| Hot reload | 3-8s | Instant |
| Test suite | 38s | 12s |
| RAM idle | 2.4GB | 200MB |

## Related

- [200+ Free Developer APIs](https://github.com/spinov001-art/awesome-free-apis-2026)
- [API Secrets Scanner](https://github.com/spinov001-art/api-secrets-scanner)
- [Supply Chain Security Toolkit](https://github.com/spinov001-art/dependency-audit-toolkit)

## License

MIT
