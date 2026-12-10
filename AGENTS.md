# box-fixtures

`Format.md` is the format of a Souvenance Box on disk, and the contract between platforms. `boxes/`, `mem/` and
`expected/` test it (see `README.md`).

- `expected/` is generated, not edited by hand. After a deliberate format change: `Format.md`, then the case in
  `../Souvenance/Scripts/mock-format.py` run on `boxes/`, then in `../Souvenance/Packages/BoxesCore`
  `UPDATE_FIXTURES=1 swift test --filter GoldenFixturesTests`, and read the diff.
- The `*.ro-crate-metadata.json` files are box-cli's: in `../box_cli`,
  `UPDATE_FIXTURES=1 python3 -m unittest tests.test_box_cli.BoxCliTests.test_exports_are_as_expected`.
- `box_cli`, `box-viewer` and the app read these files: a change here needs their tests run.
- This repository is public and has one branch, `main`: a push publishes every local commit.
