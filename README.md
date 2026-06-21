# Quarkus + Mailexam

Minimal [Quarkus](https://quarkus.io/) example that sends test mail through [Mailexam](https://mailexam.io/) SMTP via the `quarkus-mailer` extension.

Based on the [Mailexam Quarkus guide](https://wiki.mailexam.ru/en/examples/quarkus/).

## What you need

- A Mailexam account and a project with SMTP credentials.
- JDK 17+.

From your Mailexam welcome email or dashboard:

| Variable | Description |
|----------|-------------|
| `MAILEXAM_LOGIN` | SMTP login (for example, `xxxxx`) |
| `MAILEXAM_PASSWORD` | SMTP password (paired with the login) |
| Host | `{MAILEXAM_LOGIN}.mailexam.io` (used in `application.properties`) |

## Quick start (host)

1. Export environment variables (or copy from `.env.example` into your shell):

```bash
cp .env.example .env
# edit .env, then:
set -a && source .env && set +a
```

2. Run the application:

```bash
./gradlew quarkusDev
```

The server listens on `http://127.0.0.1:8080` by default.

3. Send a test message:

```bash
curl -X POST http://127.0.0.1:8080/mail/test \
  -H 'Content-Type: application/json' \
  -d '{"to":"user@example.test","subject":"Test","body":"Hello"}'
```

The message appears in the Mailexam dashboard → your project → inbox.

For a production-style run without dev mode:

```bash
./gradlew quarkusRun
```

## Environment variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `MAILEXAM_LOGIN` | yes | — | SMTP login; host is `{login}.mailexam.io` |
| `MAILEXAM_PASSWORD` | yes | — | SMTP password |
| `MAILEXAM_PORT` | no | `587` | SMTP port (`587`, `2525`, or `25`) |
| `MAIL_FROM` | no | `noreply@example.test` | Sender address |
| `HTTP_HOST` | no | `127.0.0.1` | HTTP bind address |
| `HTTP_PORT` | no | `8080` | HTTP listen port |

For port **587** STARTTLS is enabled via `quarkus.mailer.start-tls=REQUIRED`. For port **25** set `quarkus.mailer.start-tls=DISABLED`.

## Project layout

```
.
├── build.gradle
├── gradle.properties
├── src/main/java/com/example/demo/
│   ├── mail/MailService.java
│   └── web/MailController.java
├── src/main/resources/application.properties
├── .env.example
├── Dockerfile         # for local debugging only
└── docker-compose.yml
```

## Docker (debugging)

Docker is provided for local debugging. For day-to-day development, run the app on the host with `./gradlew quarkusDev` (see above).

```bash
cp .env.example .env
# edit .env with your credentials

docker compose up --build
```

Then call the same endpoint on the mapped port:

```bash
curl -X POST http://127.0.0.1:8080/mail/test \
  -H 'Content-Type: application/json' \
  -d '{"to":"user@example.test","subject":"Test","body":"Hello"}'
```

Inside the container the server binds to `0.0.0.0:8080` so the port mapping works.

## CI

Set these secrets in your CI environment:

```yaml
variables:
  MAILEXAM_LOGIN: $MAILEXAM_LOGIN
  MAILEXAM_PASSWORD: $MAILEXAM_PASSWORD
  MAILEXAM_PORT: "587"
  MAIL_FROM: "noreply@example.test"
```

After sending a message in a test, verify delivery via the [Mailexam API](https://mailexam.io/api).

## Troubleshooting

**TLS or connection error**

- `quarkus.mailer.host` must be `{login}.mailexam.io`, where `{login}` matches `MAILEXAM_LOGIN`.
- Login and password must come from the same Mailexam project.

**Variables not substituted**

- Export `MAILEXAM_LOGIN` and `MAILEXAM_PASSWORD` before `./gradlew quarkusDev`, or set them in your IDE Run configuration.

**Message not in the dashboard**

- Open the inbox of the same Mailexam project.
- Enable logging: `quarkus.log.category."io.quarkus.mailer".level=DEBUG`.

## See also

- [Mailexam Quarkus guide (wiki)](https://wiki.mailexam.ru/en/examples/quarkus/)
- [Spring Boot reference implementation](https://github.com/mailexam/Spring-Boot) — another JVM framework with Jakarta Mail
- [Spring Cloud Alibaba reference implementation](https://github.com/mailexam/Spring-Cloud-Alibaba) — microservices on the same SMTP stack
- [Ktor reference implementation](https://github.com/mailexam/Ktor) — JVM framework with Jakarta Mail
- [Quarkus Mailer guide](https://quarkus.io/guides/mailer)
- [Mailexam API documentation](https://mailexam.io/api)

## License

Apache 2.0
