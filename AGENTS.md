This is a Blood package (`package.blood` + `.blood` files), package and namespace `smtp`: sending email over SMTP with TLS from the first byte, signed in with a password, with an outbox in memory. It came out of `jamesward/hey3d`.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.

## Skills

Follow the `zen-of-projects` Skill (its "Blood Projects" section); this file records only project facts and exceptions. For the Blood language, follow the `blood` Skill; for design, domain modeling, effects and testing strategy, follow `zen-of-james`. They come from the MCP servers in `.mcp.json` and `.kiro/settings/mcp.json`. Read the relevant ones before working.

## MCP

`skills`, and `blood-skill`, which serves the `blood` Skill at the version of the `toolchain:` pin, in `.mcp.json` (enabled in `.claude/settings.json`) and `.kiro/settings/mcp.json`. In Claude Code their tools may be deferred: load them with ToolSearch.

## Build and test

```bash
blood pkg fetch && blood check && blood lint
TESTCONTAINERS_REQUIRED=1 blood test   # needs Docker: smtp_tests.blood sends to Mailpit
```

## Layout

- `mail.blood`: `smtp.Message`, the `smtp.Mailer` service, `Mailer.Console`, `Mailer.Memory` with its `smtp.Sent` for tests, `smtp.is_address`, and the message as it's sent (`smtp.wire_message`).
- `smtp.blood`: `smtp.Config`, the conversation (`smtp.steps`), and `Mailer.Live` over `tls.io`, which needs a `tls.Tls` layer from its caller (tests provide `tls.Unaudited`, or `tls.Disabled` where no connection is made).
- `outbox.blood`: `smtp.Outbox`, `Outbox.Memory`, `smtp.send_waiting` and `smtp.deliver`.
- `smtp_tests.blood`: against Mailpit in Docker, with a certificate authority made for the tests. Each test returns early when `testcontainers.should_run()` is `false`, and fails instead when `TESTCONTAINERS_REQUIRED=1`, which CI sets.
- `readme_tests.blood`: the README's examples.

## Rules

- Every code example in README.md has a matching test in `readme_tests.blood`.
- Nothing a caller passes can add a header or a command, or end the message early: a test in `mail_tests.blood` shows it for each field.
- A message's subject and text are never logged: log its `kind`.
- Keep `blood lint` free of findings in this package.

## Hostile input

Keep these (adversarial review, 2026-12):

- A server's reply is untrusted: capped at 16 KiB, never sliced at a byte offset it chose, and only its first 500 bytes go into `NotSent.why`.
- A header line stays under 998 bytes, a sender's name with RFC 5322 specials is quoted, and `Mailer.Live` refuses a sender or recipient that isn't `smtp.is_address`.
- `smtp.steps` and `smtp.wire_message` are public and trust their addresses: check them first.
- Open: `Outbox.Memory` bounds how many messages wait, not their size.

## Maintenance routine

`.factory/MAINTENANCE.md`, run by a scheduled routine.

## Exceptions

- `html` is a dependency for `html.Html` alone, the type of `Message.html`; blood-html (`whatwg`), which makes it, is a test dependency.
- Mailpit's image is pinned (`axllent/mailpit:v1.35.1`) as a stand-in for any SMTP server: there's no production version for it to track.
- Blood 0.0.30 has no SMTP, mail or MIME header code (std, `tls`, `http`), so these stay ours: `smtp.header_text` (RFC 2047 encoded words), `smtp.is_address`, the 76-column base64 bodies (`std.enc.base64_str` doesn't wrap lines), the RFC 5322 `Date:` (`http.date_header` writes HTTP's `GMT` form, and `http` is a test dependency), and `smtp.random32`, since `std.sys.Random.bytes` returns a `Vec<u8>` and TLS takes a `[u8; 32]` (`std.crypto.ed25519_keygen` returns one, but it's a signing key's seed). `smtp.trust` stays too: `tls.TrustStore` has `system()`, `from_pem` and `from_source`, but nothing that picks between them.
- `Outbox.Memory` refuses every message when `max` is 0 itself: `std.sync.Channel.new(0)`, which holds what waits, has no bound.
