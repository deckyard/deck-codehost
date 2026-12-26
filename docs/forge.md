# The Forge

A `Forge` holds the backend's name and that backend's client. `connect`
builds one from the backend's name, a host and a token (`""` for
anonymous), so the backend can come from a configuration file:

```jennifer
def gh as codehost.Forge init codehost.connect("github", "github.com", $token);
def gl as codehost.Forge init codehost.connect("gitlab", "gitlab.example.com", $token);
def fj as codehost.Forge init codehost.connect("forgejo", "codeberg.org", "");
```

For a CA certificate, timeouts, retries or plain http on a LAN, build the
client with the backend deck as it describes and wrap it with `fromGithub`,
`fromGitlab` or `fromForgejo`; that program imports the backend deck too:

```jennifer
import "@deckyard/gitlab/" as gitlab;

def c as gitlab.Client init gitlab.withTimeout(gitlab.withToken(gitlab.client("git.lan"), $token), 60000);
def gl as codehost.Forge init codehost.fromGitlab($c);
```

The github, gitlab and forgejo decks refuse plain `http://` to another
machine than this one unless the client has `withPlainHttp`, so `connect`
with such an address fails at the first request:
`codehost.fromForgejo(forgejo.withPlainHttp(forgejo.client("http://git.lan:3000")))`.

Every verb then takes the forge first, and the rest in the order the
backend decks use where they agree:

```jennifer
for (def f in [$gh, $gl, $fj]) {
    def r as codehost.Release init codehost.latestRelease($f, "me/app");
    io.printf("%s: %s\n", $f.backend, $r.tag);
}
```

- `repo` is `owner/name`. On GitLab it is the project's full path with its
  subgroups (`group/sub/app`) or its numeric id.
- `number` is an issue's or change request's number in its repository, as
  the web pages show it (GitLab's `iid`, never its instance-wide `id`).
- A branch, tag or ref of `""` means the default branch, on every forge
  (the deck looks it up where GitLab wants it named).

Gitea speaks Forgejo's API: connect to it as `forgejo` (or wrap a
`forgejo.client` with `fromForgejo`). Every write verb was run against
Gitea 1.24.
