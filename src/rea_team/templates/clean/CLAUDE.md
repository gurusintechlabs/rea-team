# Clean room rules

Claude Code loads this file automatically in every clean-room session (test-writer and rebuilder).
Add your project's rules below: preinstalled libraries, how the app starts, fonts and assets.

- The full test command is in rea-team.toml (`test_command`), run from /work.
- Stop only processes by PID. For a server you started, keep `$!` and `kill` that. For a leftover server
  on the app's port, find its PID (the test script can print it) and `kill` that PID. Never select
  processes by command text (`pkill -f`, `killall`, `ps | grep | kill`): your own Claude process has that
  text in its command line, so you would kill yourself.
- Work only from the specs. Never use the internet to look up, fetch or visit the original product,
  similar products, or their code. If you think you know something about the original that the specs do
  not say, do not use it: write it in QUESTIONS.md instead.
