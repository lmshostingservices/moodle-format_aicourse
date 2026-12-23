- 23 Dec 2026: Moodle stylelint (declaration-no-important) failed on the 3.4.6 course-index logo rules; each !important now carries the same stylelint-disable-next-line comment as the rest of styles.css. No visual change, no release.

## Build note (23 Dec 2026)
`amd/build/player.min.js(.map)` was once built with a hand script (mangled names, `"use strict"` first) and CI flagged it stale on every Moodle version. Build only with Moodle's own Grunt: `grunt amd --root=<path to plugin>` in a Moodle 5.3 checkout (plugin copied in WITH its version.php so Grunt recognises it). Output keeps names unmangled and wraps the factory in parentheses. Never commit a hand-built or mangled build.
