# Upgrading ZMK and Syncing the Fork

## Syncing from the fork upstream

The `upstream` remote points at `maatthc/zmk-crosses`. As of 2026-12-03 it has no commits that `main` lacks. `main` is "ahead" only because of local commits.

```
git fetch upstream
git log --oneline main..upstream/main   # see what is new
git merge upstream/main                 # or: git rebase upstream/main
```

Expect conflicts in `crosses.keymap` and the `.conf` files, because they are heavily customised. To take only specific changes, use `git cherry-pick <sha>`.

## Upgrading ZMK

ZMK is pinned in `config/west.yml`:

```yaml
- name: zmk
  remote: zmkfirmware
  revision: v0.3.0
  import: app/west.yml
```

`v0.3.0` was the newest tag on `zmkfirmware/zmk` as of 2026-12-03.

To upgrade when a new tag appears:

1. Change `revision` to the new tag.
2. Read the release notes and the ZMK blog for breaking changes. Check for renamed Kconfig options, keymap and devicetree syntax changes, and split BLE behaviour changes. The gotchas in `ble-split-architecture.md` may shift.
3. Commit and push. CI runs `west update` and rebuilds.
4. Flash both halves. Test split reconnect after sleep, trackballs, and the left half waking from System Off.

## Other modules

These track `main` and are not pinned, so each CI build pulls their latest commit. A change there can break the build without any commit here.

| Module | Remote | Revision |
|--------|--------|----------|
| `zmk-pmw3610-driver` | inorichi | `main` |
| `zmk-feature-appcompanion` | maatthc | `main` |
| `zmk-behavior-insomnia` | badjeff | `main` |

Pin each to a commit SHA in `west.yml` for reproducible builds. Bump the SHA deliberately when you want an update.
