# Browser measurement reference

- Use a user-visible finish line. Distinguish navigation timings, DOM updates, visible rendering, and controls that accept input. Label sampled visibility as “visible by” the observation. Match browser version, viewport, cache and warm-up conditions, hardware, journey, and instrumentation.
- For transfer measurements define the request set. Keep on-disk file size, encoded body size, decoded size, and browser-reported transfer size distinct. A smaller transfer needs separate timing evidence before it supports a faster user-visible experience.
- Check relevant navigation, appearance, visible results, and asset delivery. Record in-scope diagnostic outcomes using bounded codes such as `asset-failed` or `unexpected-result`. Keep raw app diagnostics, console output, screenshots, traces, request details, and user data out of the collected evidence.
