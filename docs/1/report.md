# Modernisation report

## Overview
52,742 tracked files, 416 MB. All but about 85 files are compiled Rubies. The hand-written code is the wrappers, five tools, the certificates and the CI file.

## Applied
| Area | Problem | Change |
|---|---|---|
| Certificates | Bundle of 2014: 54 of 153 roots expired, Let's Encrypt root missing | Mozilla bundle of 13 August 2026 (121 roots, none expired) |
| Wrappers | 30 generated per-OS scripts. Some had `/Users/stephan/...` paths. Linux broke on folders with spaces | One `bin/shipyard/launch.sh` |
| Linux bundle | Its shebang pointed to `/home/stephan/...` | The launcher runs it with the bundled Ruby |
| Build script | Continued after errors, broke on spaces, 200 lines to generate wrappers | Stops on errors, about 50 lines, parallel make |
| macOS relinking | Links worked only from the root of the repository. Files with spaces were skipped. Used sudo and hid errors | Links relative to each file, new signatures, no sudo, errors shown |
| Link checker | Did not see `/opt/homebrew` or relative links | Finds each non-system absolute or relative link, exit code 1 |
| Tests | Exit code 0 when a test failed. A missing library stopped the script | Exit code 1, and the other tests still run |
| CI | Travis file | GitHub Actions on Linux and macOS |
| Windows wrappers | Broke on folders with spaces | Quoted paths |

## Reported, not changed
1. **Bundled Rubies are end-of-life (highest value).** 2.1.2 and 2.3.1 no longer get security fixes, and their OpenSSL is old too. New binaries must be built on each platform.
2. **The bundled macOS Ruby is not portable.** `link_checker.rb` finds 140 bad links. The `ruby` program itself needs `/usr/local/opt/gmp`. It is Intel only. Its `bundle` does not work: bundler is in a folder with a wrong name (`gems/2.1.0 ruby`).
3. **The bundled Linux Ruby is 32-bit x86.** Most systems now need extra 32-bit libraries for it, and ARM cannot run it.
4. **Binaries in git.** Put one archive for each platform in GitHub Releases, and keep only the tools in git. The history stays large unless it is rewritten, which breaks existing clones.
5. **The Windows build script is broken** (Visual Studio 2010, Unix commands). It also writes the old unquoted wrappers. Packaging a RubyInstaller archive is simpler.
6. **`freebsd_ruby` has no `ruby` program.** Delete the folder, or build a binary.
7. **Six file names differ only in upper and lower case.** Thus a macOS checkout always shows six changed files in `linux_ruby/share/ri`. Removing the documentation (`share`, 125 MB on macOS and 62 MB on Linux) fixes it, but `ri` then has no data.
8. **`testrb` was removed in Ruby 2.2.** Its wrappers fail with a new Ruby. Remove them with the upgrade.
9. **The Gitter badge** is probably of no use now. Check if the room is still used.
