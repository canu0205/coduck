<img src="assets/coduck.svg" alt="coduck rubber duck" width="96">

# coduck

**multiple chatgpt accounts. one codex cli.**

the name combines codex with rubber duck debugging: a small coding companion
that lets you choose which account talks to codex.

switch between work, personal, and school accounts while keeping your chatgpt
desktop app signed in. your codex settings, instructions, skills, memories, and
local session files stay shared. your usual `codex` login stays separate.

![coduck demo](assets/coduck-demo.gif)

## install

requires **macos** and **codex cli 0.154.0 or newer**.

coduck uses Codex's app-server protocol and checks the installed CLI at startup.
newer Codex versions are accepted when that protocol remains compatible.

1. install with curl

```sh
curl --proto '=https' --tlsv1.2 -LsSf \
  https://github.com/canu0205/coduck/releases/latest/download/coduck-installer.sh | sh
```

add Coduck to your `PATH` so the `coduck` command works in every Terminal window:

```sh
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.zshrc
```

then close and reopen Terminal.

2. build from source

to build from source, install rust 1.90+ and run:

```sh
cargo install --git https://github.com/canu0205/coduck --locked
```

## use

```sh
coduck login work
coduck login personal
coduck list

coduck
coduck -p work
coduck --profile personal

coduck resume
coduck resume -p work
coduck resume -p work --last
coduck resume -p work SESSION_ID

coduck logout personal
```

- without `-p`, launch and resume use your usual Codex login. `-p` selects a
  saved Coduck account. the desktop login stays unchanged.
- `coduck resume -p work` opens the native picker with local sessions from
  all accounts. use `--all` to include other directories. the picker does
  not label the original account.
- choosing a session keeps its original ID. your next prompt can send its
  history to the selected account. choose a profile allowed to use that data.
- `coduck resume` without a profile and automatic `--last` selection keep
  the usual Codex account filter.
- existing `coduck run work` and `coduck run work --resume SESSION_ID` commands still work.
- each name saves a separate login. run the same profile in multiple terminal
  panes, tabs, or windows. closing a session keeps you signed in.

- `coduck logout personal` signs out only that profile. close its other running
  sessions first; login/logout cannot change credentials used by another session.

- early macos prototype. other codex versions, named codex configuration profiles,
  and ctrl-z suspension are not supported yet.

## license

mit. the mascot is cc0.
