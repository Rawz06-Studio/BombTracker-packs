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

## Licence and credits

The packs are open to anyone: their files are dedicated to the public domain
under [CC0 1.0](LICENSE). Copy them, change them, publish your own versions:
you need no permission. Please keep the credits below when you build on them.

- **LinSoraK**, for LinSoTracker, the tracker these packs start from: its
  templates (OoT 64, Twilight Princess) and item sheets.
- **ZorroDisco**, for the Compact trackers (OoT and Twilight Princess).

Two kinds of files are not covered by CC0:

- **Game images.** The Ocarina of Time and Twilight Princess images and the
  game names belong to Nintendo, not to this project nor to the authors of the
  packs. They are used here for a free, non-commercial fan tool, as fan wikis
  and other randomizer trackers do. BombTracker is not affiliated with or
  endorsed by Nintendo. If you are a rights holder and want an image removed,
  open an issue.
- **Fonts.** Each font keeps its own licence, given in the `fonts/README.md`
  of its pack.

Adding a pack to the store means agreeing to publish its own work under CC0,
with the same exceptions.
