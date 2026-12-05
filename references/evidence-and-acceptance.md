# Evidence and acceptance

Every implementation slice should return:

- exact commit, branch, or change identifier;
- files and scope changed;
- build and test commands with results;
- runtime, API, or screenshot evidence when relevant;
- verified facts;
- unverified assumptions;
- residual risks and follow-up work;
- merge/release state and the next decision gate.

Acceptance must test the requested behavior, not only compilation. For UI work include relevant themes, locales, window sizes, states, and binding diagnostics. For integration work include stable identifiers and read-back evidence where available.
