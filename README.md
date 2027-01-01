# blood-smtp

Sending email from [Blood](https://github.com/anomalyco/blood) over SMTP with TLS from the first
byte (port 465, as Gmail offers it), signed in with a password. Package and namespace `smtp`.

- The server's certificate is always checked, and there's no plain-text fallback. STARTTLS (port
  587) isn't supported.
- A message is plain text, with an HTML version if you want one. The HTML is an `html.Html`, the
  type that [blood-html](https://github.com/jamesward/blood-html)'s templates render.
- An address or a subject can't add a header or a command: `smtp.is_address` refuses what could,
  and subjects are encoded (RFC 2047). Bodies are base64, so no line of theirs can end the message.
- An outbox in memory lets a request leave a message to be sent in the background.
- A mailer in memory keeps what it's given, for tests to read.

> Blood is pre-alpha, and so is this library. Blood's TLS (`pkg/tls`), which it sends with, is
> unaudited.

## Sending

```blood
let gmail = smtp.Config {
    host: "smtp.gmail.com",
    port: 465,
    user: "me@example.com",
    password: app_password,
    from: "me@example.com",
    name: "My app",
}
provide { tls.Unaudited, smtp.Mailer.Live(gmail) } {
    smtp.Mailer.send(smtp.Message { to: "ann@example.com", subject: "Hello", text: "It works.\n" })?
}
```

`smtp.Mailer.Live` needs a `tls.Tls` layer: `tls.Unaudited` is Blood's own TLS. Provide it once, at
`main` or a test's root, beside the mailer or above it, and add
`Dep { name: "tls", source: .Blood, caps: [.Fs] }` to your `package.blood`.

`smtp.Mailer.send` returns once the server has accepted the message, and fails with
`smtp.NotSent`, whose `why` says what went wrong. It opens one connection for each message.
`extra_ca` (PEM) adds certificate authorities to the system's, for a mail server of your own, and
`timeout_ms` bounds the whole conversation (20 seconds by default).

`smtp.Mailer.Console` prints messages instead of sending them, for development. It prints codes
and links too, so don't use it where others read the log.

## HTML

Mail programs drop a `<style>`, or some of it, so the HTML of a message is styled on its elements.
Write it as a blood-html document with `inline_styles: true`, which checks the template when it's
compiled and escapes every value:

```blood
@derive(whatwg.Document)
@whatwg.Document(inline_styles: true, src: """
    <!doctype html>
    <html lang="en">
    <head><meta charset="utf-8"><title>Your code</title></head>
    <body style="font-family:Arial,Helvetica,sans-serif">
    <p style="font-size:32px;font-weight:bold">{{code}}</p>
    </body>
    </html>
    """)
pub struct readme.CodeMail { code: str }

let m = smtp.Message {
    to: "ann@example.com",
    subject: "Your code",
    text: "Your code is 123456\n",
    html: .Some(whatwg.render_page(readme.CodeMail { code: "123456" })),
    kind: "sign-in",
}
```

A message with HTML is sent as `multipart/alternative`, the plain text first. Its `kind` says what
it's about, and is all that the log says of it: a subject or a text can hold a code, a link or
someone's words.

## The outbox

Sending takes seconds. A request can leave the message in an `smtp.Outbox` instead, and
`smtp.deliver` sends what waits, in a task of its own, until its scope is cancelled:

```blood
provide { tls.Unaudited, smtp.Outbox.Memory(1_000), smtp.Mailer.Live(gmail) } {
    let mailer = fork { smtp.deliver() }
    // ... serve requests that call smtp.Outbox.put(m), which is `false` when 1,000 wait ...
}
```

The outbox is in memory only, since a message may let its reader sign in. A message that can't
be sent is logged by its `kind` and dropped: whoever asked for it can ask again.
`smtp.send_waiting()` sends what waits once, and answers how many went.

## Testing what's sent

`smtp.Mailer.Memory(max)` keeps messages in place of sending them, and `smtp.Sent`, which it also
provides, lets a test read them: `take()` answers the oldest one not yet taken (`None` when there's
none), and `all()` answers all of them, oldest first, without taking them. Each is the
`smtp.Message` that was sent, with its `to` and its `kind`:

```blood
fn readme.invite(to: str) needs { smtp.Mailer } fails { smtp.NotSent } {
    smtp.Mailer.send(smtp.Message { to: to.clone(), subject: "Join us", text: "https://example.com/join\n", kind: "invite" })?
}

provide { smtp.Mailer.Memory(100) } {
    readme.invite("ann@example.com")?
    let .Some(m) = smtp.Sent.take() else { assert false; return }
    assert m.to == "ann@example.com" && m.kind == "invite" && m.text.contains("/join")
}
```

Like `smtp.Mailer.Live`, it fails with `smtp.NotSent` for a recipient that isn't an address. It
also fails while `max` messages are kept and not taken, so a test that never takes them can't
fill the memory. Both services are shareable: a server in a `fork` below the `provide` sends to
the same memory that the test reads. It needs no TLS.

## Testing

```bash
blood pkg fetch && blood check && blood lint
TESTCONTAINERS_REQUIRED=1 blood test   # needs Docker, for Mailpit
```
