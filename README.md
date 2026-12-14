## Ayman A. M. Suliman

PhD in Computer Science. I work on cryptography and security, and I study concurrency and shutdown bugs in open-source servers.

## Open-source contributions

- **Vinyl Cache (formerly Varnish Cache):** found and reproduced a lost-wakeup race in the expiry thread that delayed shutdown until `cli_timeout`; proposed the one-line fix, merged upstream with credit (Dec 2026). [Issue #4687](https://code.vinyl-cache.org/vinyl-cache/vinyl-cache/issues/4687) · [commit 68d27be](https://code.vinyl-cache.org/vinyl-cache/vinyl-cache/commit/68d27be74e)
- **memcached:** found a lost-wakeup race in the logger thread that could hang graceful shutdown in `logger_stop()`; fixed upstream with reporter credit and shipped in 1.6.47 (Dec 2026). [Issue #1348](https://github.com/memcached/memcached/issues/1348) · [commit 1a476d4](https://github.com/memcached/memcached/commit/1a476d4bb7d83f58328e776ea6d6abf92a1ff2b9)
