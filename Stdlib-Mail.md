# Mail

> **API reference:** [Mail on the docs site](https://jacket.matteopolak.com/api/Mail) has every declaration with its signature, examples and source link.

Sending email through an SMTP server.

Fill in a `Mail_Server` and a `Mail_Message` and call `mail_send`, which delivers the message with libcurl and returns
whether the server accepted it. It blocks until the exchange is over, reports failures through `context.logger` and
its result rather than stopping the program, and borrows every string it is given. See `mail_send` for what is
checked up front and how TLS is used.

## Import

```jai
#import "Mail";
```

## Types

| Name | Summary |
| --- | --- |
| `Mail_Message` | One email for `mail_send`. |
| `Mail_Server` | The SMTP server `mail_send` talks to, and how it logs in. |

## Procedures

| Name | Summary |
| --- | --- |
| `mail_send` | Sends `msg` through the SMTP server `smtp` and returns whether the server accepted it. |

---

Generated from [`stdlib/Mail/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Mail/module.jai) and its doc comments. Fix the source, not this page.
