# PocketBase site mirror

This is **PocketOne's maintained mirror of the [PocketBase site](https://ganigeorgiev.com/pocketbase/site)**: the
source of [pocketbase.io](https://pocketbase.io) and its documentation.

PocketOne keeps it current and builds on it (its docs and tools read PocketBase's documentation from here). It is
**not** PocketBase's own repository. The PocketBase site is written by Gani Georgiev and lives at
[ganigeorgiev.com/pocketbase/site](https://ganigeorgiev.com/pocketbase/site), which is the source of truth. PocketBase
doesn't publish a GitHub mirror itself (its old `github.com/pocketbase/site` is archived), and PocketOne is not
affiliated with or endorsed by PocketBase or Gani Georgiev.

## What's here

- Every branch and tag of the PocketBase site (`master`, ...), exactly as upstream has them.
- Refreshed once a day by [`.github/workflows/mirror.yml`](.github/workflows/mirror.yml) on this branch.
- Fast-forward only: if upstream ever rewrites a branch or moves a tag, the run fails and a person looks at it. Nothing
  here is ever force-pushed over upstream's history.
- This `mirror` branch is the only thing PocketOne adds. Upstream's files never change here.

To use it as a remote:

```
git remote add pocketbase-site https://github.com/pocketonehq/pocketbase-site.git
```

## Issues and changes

Report problems with the PocketBase site or docs, and send changes, to PocketBase upstream, not here. Issues are off on
this repository.

## License

The PocketBase site is MIT licensed, Copyright (c) Gani Georgiev. See `LICENSE.md` on any mirrored branch.
