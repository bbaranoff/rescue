# secours

The rescue image.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: initramfs.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/secours`), `make deb`, the PPA.

## Files (8)

| file | from osmo-operator |
|---|---|
| `secours/build-secours.sh` | same path |
| `secours/init` | same path |
| `secours/keys/alpine-devel@lists.alpinelinux.org-4a6a0840.rsa.pub` | same path |
| `secours/keys/alpine-devel@lists.alpinelinux.org-5261cecb.rsa.pub` | same path |
| `secours/keys/alpine-devel@lists.alpinelinux.org-6165ee59.rsa.pub` | same path |
| `secours/osmo-secours` | same path |
| `secours/osmo-secours-controle.py` | same path |
| `secours/test-demarrage.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
