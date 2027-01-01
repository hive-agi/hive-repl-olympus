# hive-repl for Olympus

<!-- hive-badges -->

[![Clojars Project](https://img.shields.io/clojars/v/io.github.hive-agi/hive-repl-olympus.svg)](https://clojars.org/io.github.hive-agi/hive-repl-olympus)
[![cljdoc](https://cljdoc.org/badge/io.github.hive-agi/hive-repl-olympus)](https://cljdoc.org/d/io.github.hive-agi/hive-repl-olympus/CURRENT)
[![release](https://github.com/hive-agi/hive-repl-olympus/actions/workflows/release.yml/badge.svg)](https://github.com/hive-agi/hive-repl-olympus/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

<!-- /hive-badges -->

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
