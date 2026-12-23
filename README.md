# hive-repl for Olympus

Focusing an agent in Olympus shows its REPL sessions, the JVMs they run on and
its recent evals, read from [hive-repl](https://github.com/hive-agi/hive-repl).

The addon is a manifest and nothing else. Its constructor is hive-olympus's
generic lens brick, `hive-olympus.lens-brick/addon-ctor`; its lens fn is
`hive-repl.feed/agent-lens`. It is a separate addon so that hive-repl itself
does not depend on Olympus.

Until hive-repl is published, resolve the sibling checkout with an untracked
`local.deps.edn`:

```clojure
{:deps {io.github.hive-agi/hive-repl {:local/root "../hive-repl"}}}
```

MIT license.
