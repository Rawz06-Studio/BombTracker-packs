# BombTracker packs

The pack store of [BombTracker](https://github.com/Rawz06-Studio/BombTracker).
Every folder of [`packs/`](packs) is one pack; the app lists them in the
*Store* tab of its *Packs* screen and installs them with the packs they need.

## Publishing a pack

1. Write the pack as described in BombTracker's
   [pack format](https://github.com/Rawz06-Studio/BombTracker/blob/main/docs/05-format-packs.md),
   and check it with `tracker validate`.
2. Open a pull request that adds `packs/<pack id>/`. The folder name is the
   pack's `id`.
3. The CI validates the pack with BombTracker's own packs, which yours may
   `require`. RawZ06 or a trusted reviewer reads it and merges it.
4. Once merged, the CI publishes the store on GitHub Pages:
   `index.json`, and the files of each pack under `packs/<id>/<version>/`.

To change a pack, raise its `version` (`x.y.z`, see the
[versioning rules](https://github.com/Rawz06-Studio/BombTracker/blob/main/docs/03-rules.md)):
a published version never changes, and the CI refuses a changed pack that
keeps its version. The app then offers *Update* to the players who have it.
