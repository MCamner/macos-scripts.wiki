# Release Flow

Recommended release flow:

```bash
git status
./tools/scripts/doctor.sh
./terminal/release/mq-release-check.sh
./release.sh --dry-run <version>
./release.sh <version>
```

`release.sh` pushes a `release/v<version>` branch and opens a pull request. It
does not tag or push to `main`. After the pull request is merged:

```bash
git checkout main && git pull --ff-only origin main
git tag -a v<version> -m "v<version>"
git push origin v<version>
./release.sh --publish-wiki <version>
```

`--publish-wiki` updates [[Command-Reference]] and only runs from the tagged
commit.

Before release, verify:

* working tree is clean
* VERSION matches release target
* CHANGELOG.md has entry
* README badges are correct
* smoke tests pass
* no secrets are present
* rollback path exists
