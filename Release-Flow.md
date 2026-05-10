# Release Flow

Recommended release flow:

```bash
git status
./tools/scripts/doctor.sh
./terminal/release/mq-release-check.sh
./tools/release.sh --dry-run <version>
./tools/release.sh <version>
```

Before release, verify:

* working tree is clean
* VERSION matches release target
* CHANGELOG.md has entry
* README badges are correct
* smoke tests pass
* no secrets are present
* rollback path exists
