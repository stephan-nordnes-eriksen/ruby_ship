# Plan

1. Wrappers: one `bin/shipyard/launch.sh` in place of 30 generated per-OS scripts. Quote paths in the .bat files.
2. `tools/ruby_ship_build.sh`: remove the wrapper generator, stop on errors, quote paths.
3. macOS relink tools: links that do not depend on the current folder, no sudo, names with spaces, Homebrew on Apple silicon.
4. `cacerts.pem`: replace the 2014 bundle with the current Mozilla bundle.
5. CI: replace the dead Travis file with GitHub Actions. Make the test script fail when a test fails.
6. README, .gitignore, backup files.
7. Report, not change: the bundled Ruby binaries, the Windows build, FreeBSD, the repository size.
