# MQLaunch

MQLaunch is the main terminal command surface for macos-scripts.

Run `mqlaunch` to open the Main Menu:

* Workflows
* System
* Git
* Release
* Dev
* Repos
* MQ HAL
* Agent
* MQ Obsidian
* Recommendations

Performance and Network are also on the Main Menu, as `p` and `n`. Type `/` for
the command palette and `?` for the help index.

Main launcher:

```bash
~/macos-scripts/terminal/launchers/mqlaunch.sh
```

Useful commands:

```bash
mqlaunch help             # command index
mqlaunch palette          # fuzzy search across every command
mqlaunch doctor           # environment check
mqlaunch dashboard        # MQ Stack Control Center in the terminal
mqlaunch pulse            # read-only operator cockpit
mqlaunch next             # the single next action
mqlaunch ask "question"   # ask about the repo
```

See [[Commands]] for more, or
[docs/COMMANDS.md](https://github.com/MCamner/macos-scripts/blob/main/docs/COMMANDS.md)
for every command and flag.
