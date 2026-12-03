# Reference

## File Structure

```text
├── compose.yaml         # Docker Compose file
├── .env.dist            # Environment variables template
├── .env.traefik.dist    # Traefik environment variables template
├── config/              # Traefik configuration
│   ├── middlewares.yaml # Middlewares configuration
│   └── tls.yaml         # TLS configuration
└── volumes/             # Directory for symbolic links of persistent volumes
```

## Variables

| Name                        | Description                                     | Default value             | Enabled |
| --------------------------- | ----------------------------------------------- | ------------------------- | ------- |
| ACME_DNS_CHALLENGE          | Activate DNS-01 Challenge                       | `false`                   | true    |
| ACME_DNS_CHALLENGE_PROVIDER | Use a DNS-01 based challenge provider rather than HTTPs | `gandiv5`         | true    |
| ACME_EMAIL                  | Email address used for ACME registration        | `webmaster@my.domain.tld` | true    |
| ACME_HTTP_CHALLENGE         | Activate HTTP-01 Challenge                      | `false`                   | true    |
| ACME_TLS_CHALLENGE          | Activate TLS-ALPN-01 Challenge                  | `true`                    | true    |
| DEFAULT_DOMAIN              | Default TLS domains                             | `my.domain.tld`           | true    |
| HTTP_PORT                   | HTTP listen port                                | `80`                      | true    |
| HTTPS_PORT                  | HTTPs listen port                               | `443`                     | true    |
| NETWORK_NAME                | External network name                           | `web`                     | true    |
| VERSION                     | Tag of the Docker image of Traefik              | `v3.6`                    | true    |

## Traefik Environment Variables

| Name                                                    | Description               | Default value | Enabled |
| ------------------------------------------------------- | ------------------------- | ------------- | ------- |
| TRAEFIK_ACCESSLOG                                       | Enable access log         | `true`        | false   |
| TRAEFIK_API                                             | Enable API                | `true`        | false   |
| TRAEFIK_API_INSECURE                                    | Enable API Insecure Mode  | `true`        | false   |
| TRAEFIK_ENTRYPOINTS_WEB_HTTP_REDIRECTIONS_ENTRYPOINT_TO | The target entry point to enable (permanent) redirecting of all incoming requests on web entry point | `websecure` | true |
| TRAEFIK_LOG_LEVEL                                       | Log Level                 | `DEBUG`       | false   |
| TRAEFIK_CERTIFICATESRESOLVERS_MYRESOLVER_ACME_CASERVER  | ACME CA Server URL | `https://acme-staging-v02.api.letsencrypt.org/directory` | false |
| TRAEFIK_METRICS_PROMETHEUS                              | Enable Prometheus Metrics | `true`        | false   |

This list is non-exhaustive and provided as an example.
Since the configuration is passed to the service, you can add any environment variable supported by Traefik.
Please refer to the [official documentation](https://doc.traefik.io/traefik/reference/install-configuration/configuration-options/)
for the complete list.

## Security

- TLS 1.2 minimum
- Secure cipher suites (excludes obsolete algorithms)
- HTTP security headers (HSTS, CSP, X-Frame-Options, etc.)
- API disabled by default
- Let's Encrypt certificates automatically renewed

<!-- markdownlint-disable-file MD060 -->
