# Errors

Every failure is a `CodehostError`:

| Field | Meaning |
|---|---|
| `kind` | `"codehost"` (`ERROR_KIND`) |
| `message` | what failed, starting with who reported it: the backend deck's own message (`github: GET /repos/me/app: HTTP 404: Not Found`) or `codehost: ` for a check of this deck's |
| `status` | the HTTP status the forge answered: 404 for something that is not there or not visible, 401 / 403 for the token, 409 / 422 for a conflict; 0 for a local check |
| `backend` | `github`, `gitlab` or `forgejo` |

The generic kinds pass through untouched, as the backend threw them:
`"limit"` (a list past the backend's page cap, a download over
`maxBytes`), `"timeout"`, `"closed"`, `"cancelled"` and `"net"`. A `"net"`
error is the `net.NetError` the transport threw for a refused, reset or
unreachable connection, a name that does not resolve or a failed TLS
handshake, with `op`, `reason`, `sent` and `replied` to read. Match the kind first, then read
the fields; never match the message:

```jennifer
try {
    def r as codehost.Release init codehost.release($f, "me/app", "9.9.9");
} catch (e) {
    if ($e.kind == codehost.ERROR_KIND and $e.status == 404) {
        io.printf("no such release on %s\n", $e.backend);
    } elseif ($e.kind == "timeout") {
        io.printf("the forge is slow\n");
    } else {
        throw $e;
    }
}
```

A helper that receives the caught error is typed `codehost.CodehostError`,
not `Error`. On interpreters before the thrown-struct fix (`14fad43`) a
struct caught from another module loses its module identity; read the
fields as above instead of declaring the type.
