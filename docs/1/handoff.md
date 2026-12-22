# Handoff

**Done:** see report.md (applied changes and reported items). One commit on tm/1.

**Decisions**
- `bin/ruby_ship*.sh` keep their names. The per-OS scripts in `bin/shipyard` are gone: `launch.sh` does their work, and the build script no longer writes wrappers.
- The launcher unsets GEM_HOME and GEM_PATH. The old wrappers overwrote them, on macOS with a wrong path.
- cacerts.pem is a copy of the Homebrew file `share/ca-certificates/cacert.pem` (the Mozilla bundle from curl.se), because curl.se is blocked in the sandbox.

**Not tested**
- A real Ruby build, and the GitHub workflow: the sandbox blocks the download, and a person must start `tm 1 actions`.
- The bundled Rubies: this Mac cannot run Intel, Linux or Windows programs.
- The .bat files: no Windows.

**Notes**
- Tests used a stub source archive: a small C program that loads two dylibs and then starts /usr/bin/ruby.
- On macOS, git always shows six changed .ri files in linux_ruby (names that differ only in case). Do not commit them: add files by path.
- Follow-ups: task 5 (new binaries), task 6 (Windows build).
