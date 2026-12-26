---
cairn: log
change: a-pipe-is-read-as-it-comes
landed: 2026-12-26
---

# A pipe is read as it comes

The audit before the merge gave each application a configuration through a pipe (`-c <(sops -d ...)`, `-c /dev/stdin`, a FIFO): the module rewound every file before reading it, which a pipe refuses, so all six failed on `Illegal seek` where their releases read it. Only a file the module holds open needs the rewind.

Capabilities touched: fs.
