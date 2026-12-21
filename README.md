# Fixtures

A boxes folder, four packages, and what the Swift core reads from them. They are the first tests
of any other reader of the format (`Format.md`): read the same files, get the same record.
The format itself, written as a Box: [doi:10.5281/zenodo.25497074](https://doi.org/10.5281/zenodo.25497074).
Cite as: Bas Meijer, *box-fixtures*, Zenodo, [doi:10.5281/zenodo.25502812](https://doi.org/10.5281/zenodo.25502812) (all versions).

| Path | What |
|---|---|
| `boxes/` | A boxes folder as it lies on a device: five Boxes and `.boxes/` with six relation logs |
| `boxes/Old friends weekend`, `Grandma's 90th` | People, places, events, notes and painted pictures; Mila is in both. From `Scripts/mock-friends.py` |
| `boxes/US presidents and wars` | Fourteen presidents, parties, wars, a table each. From `Scripts/mock-presidents.py` |
| `boxes/Apollo Moon flights` | Nine flights, 24 astronauts, places, a table a flight. From `Scripts/mock-apollo.py` |
| `boxes/Format corner cases` | One case for each rule that is easy to get wrong; the table is in `Format.md` §11. From `Scripts/mock-format.py` |
| `mem/*.mem` | The four mock Boxes as packages, made by `Scripts/make-mem.py`, licensed CC BY 4.0 in `memory.json`, each with what a catalogue asks (`Format.md` §2): Apollo all six members, the presidents four, Grandma's two, the weekend its language alone |
| `expected/index.json` | Read from `boxes/`: `folders`, `nodes` (newest first), `edges` (oldest first), `search` (query → item ids, newest first), `inferred` (the file without a sidecar → type and title), `unreadable` (the file whose sidecar cannot be read) |
| `expected/mem.json` | Each package unpacked into an empty boxes folder: the Box it made, its items by path, the ids of its relations in file order |
| `expected/<name>.ro-crate-metadata.json` | The RO-Crate export of each package (`box-cli-plan.md` §6.3), as `box-cli` makes it; the app's exporter must give the same after parsing |
| `expected/<name>.datacite.xml`, `.oai_dc.xml`, `.lom.xml` | The catalogue record of each package as DataCite XML, as Dublin Core and as IEEE LOM, without a DOI (`box-cli-plan.md` §6.6), as `box-cli record --as` writes it; a port must give the same bytes |
| `expected/<name>.inveniordm.json` | The same record as the draft an InvenioRDM repository (Zenodo) takes, as `box-cli record --as inveniordm` writes it; a port must give the same after parsing |

## Using them from another platform

1. Copy this folder into the port's repository.
2. Point the port's core at a **copy** of `boxes/` (a reader may write an index cache or create
   `Inbox`) and compare what it reads with `expected/index.json`.
3. Unpack each file of `mem/` into an empty folder and compare with `expected/mem.json`.
4. Compare as values, not as text. Dates in the record are UTC; in the fixtures they carry
   offsets. Numbers such as `1` and `1.0` are the same.

Things to know before the first comparison:

- `folders` contains `Inbox`: opening a boxes folder makes it.
- `nodes` are `{meta, relativePath}`; `meta` is the sidecar as read, with every default filled
  in and absent fields left out.
- The file without a sidecar, the file with the torn sidecar and the hidden file are not in
  `nodes`. A reader must leave the torn sidecar byte for byte as it is.
- The packages carry `._<name>` entries, as zips made on a Mac do. They are not items. Their entry names are UTF-8
  without the zip's UTF-8 flag, as packages from before Build 68 have them. Re-packing with `make-mem.py` today
  makes neither: the license (2026-11-25) and the catalogue members (2026-12-11) were put into each `memory.json` in
  place, every other entry as it was.
- In "Format corner cases" the `.m4a` and the `.pdf` are not real media, and both pictures are
  2 × 2 pixels. They test reading, not playing.

## Changing them

Never by hand. The Boxes come from the scripts above, which give the same bytes every time
except for the painted pictures and the two events' ids in `mock-friends.py`. The record comes from
the core:

```bash
python3 Scripts/mock-format.py Fixtures/boxes
```

```bash
cd Packages/BoxesCore && UPDATE_FIXTURES=1 swift test --filter GoldenFixturesTests
```

The exports come from `box-cli`, cloned next to this repository:

```bash
cd box_cli && UPDATE_FIXTURES=1 python3 -m unittest tests.test_box_cli.BoxCliTests.test_exports_are_as_expected
```

Compare an export with `python3 box_cli/tools/compare_jsonld.py a.json b.json`.

Then read the difference in `expected/` before committing it. `GoldenFixturesTests` runs with
the rest of the core tests and fails when the core reads these files differently.

More for developers: <https://sunshine-it.eu/souvenance/developers/>
