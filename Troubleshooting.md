# Troubleshooting

## mqlaunch does not find a command

Check:

```bash
which mqlaunch
type mqlaunch
echo "$PATH"
```

Check repo launcher:

```bash
ls -la ~/macos-scripts/terminal/launchers/
```

Run directly:

```bash
~/macos-scripts/terminal/launchers/mqlaunch.sh
```

## Script permission issue

```bash
chmod +x ~/macos-scripts/terminal/launchers/mqlaunch.sh
chmod +x ~/macos-scripts/tools/scripts/*.sh
```

## Release has no changelog text

Check that `CHANGELOG.md` contains the exact target version before running release.

Example:

```bash
grep -n "0.1.2" CHANGELOG.md
```
