# Releasing

1. Update `version` in `Cargo.toml`.
2. Add a section to `CHANGELOG.md` and a `<release>` entry to
   `res/metainfo/io.github.n1th1n_19.Ember.metainfo.xml`.
3. Merge to `main` with CI passing.
4. Tag and push:
   ```sh
   git tag -a vX.Y.Z -m "Ember X.Y.Z"
   git push origin vX.Y.Z
   ```

The Release workflow checks the tag matches `Cargo.toml`, builds every `.deb` with
`packaging/build-deb.sh`, and attaches them to the GitHub release. `ember update` and the
installer pick up the new release automatically.

If you rename or drop a file Ember installs in users' home folders, add the old path to
`OBSOLETE` in `install.sh` so updates clean it up.
