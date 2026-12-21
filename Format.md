# The format on disk

**Status:** built. Describes the format as Build 132 of the Souvenance app writes it (schema version 6,
`boxesSchemaVersion` in the app's `Packages/BoxesCore`), checked with the app's `GoldenFixturesTests` on 11 December 2026.

What a boxes folder holds, byte by rule, for anyone who reads or writes the same folder from other code: the Android app, the web app, a script.

This is the contract between platforms. A Box written on an iPhone must open unchanged anywhere else, and the reverse.

The contract is tested. `boxes/` holds a boxes folder, `mem/` four packages, and `expected/` what the Swift core reads from them. The app's `GoldenFixturesTests` (in `Packages/BoxesCore`, with this repository cloned next to the app) fails when the core reads them differently; a port passes when it reads the same. See §11.

## 1. The rules

1. **File is truth.** Every item is an ordinary file in a folder. Delete every app and the content is still there, readable.
2. **Metadata is a sidecar.** `<file>.meta.json` beside each file. The file itself is never changed to hold metadata.
3. **Relations are separate.** Append-only logs in `.boxes/`, one per device. Never in a sidecar.
4. **The rest is derived or a preference.** Everything else in `.boxes/` can be rebuilt, or is a choice about how something looks.
5. **Ids are stable, paths are not.** An item is its id (a UUID string; a received one that is not a UUID is replaced on import). Relations never hold a path, so moving and renaming break nothing. Two items with one id (a Box copied in the Finder): the older keeps it, the other gets a new id, written to its sidecar by a reader that writes. Of two with the same `created` the original is the file that was in its folder first, else the one with the shorter path.

## 2. The boxes folder

```
<root>/                            "Boxes" in the App Group container, a folder the person chose,
│                                  or a folder in iCloud Drive
├── Inbox/                         made when the folder is opened; where shared things land
├── <Box>/                         every folder is a Box; Boxes nest
│   ├── .box.json                  the Box's stable id, license and what a catalogue asks, {"id": "<uuid>", "license": …}
│   ├── Harbour.jpg                an item
│   ├── Harbour.jpg.meta.json      its sidecar
│   └── <Box>/…
└── .boxes/                        state, never content
    ├── graph-<device>.jsonl       relations, one log per device (§6)
    ├── graph.jsonl                the single log of the first versions; read, then migrated
    ├── memory-*.json, …           per-Box preferences and authored arrangements (§9)
    ├── example.json               what the first launch installed (§9)
    ├── trash/                     deleted items and Boxes, kept 30 days (§9)
    ├── staging/                   scratch space while the Share Extension copies
    └── waiting/                   packages too big for the Share Extension to unpack
```

- **An item** is a regular file whose name does not start with `.` and does not end in `.meta.json`. Hidden files are never items. Hidden folders, `.boxes` among them, are never entered.
- **A Box** is any folder that is not hidden, at any depth. Its identity is its path relative to the root, with `/` between the parts; the root is `""`. The app shows a path as a Box and its sub-Boxes.
- **Opening a root** makes the root, `Inbox`, `.boxes`, `.boxes/trash` and `.boxes/staging` if they are missing. Nothing else is written until something changes.
- **`Outbox`** at the top level is a leftover of older builds, which kept exported packages there. The app no longer writes it and does not show it as a Box; its items are still read. 
- **Paths** in every file of the format are relative to the root. Never store an absolute path: the root moves between the container, a chosen folder and iCloud Drive.
- **iCloud Drive** stands in for a file it has not downloaded with a hidden `.<name>.icloud`.
  Such a file is listed under its real name. An item whose sidecar is still a placeholder waits: it is not given a new sidecar, which would give it a new id.

### File names

Names are chosen by the writer; a reader takes any name. The Swift writer makes a name safe
(`FileNaming.safe`): `/ \ : * ? " < > |`, control characters and line breaks become a space,
runs of whitespace collapse to one space, leading dots are removed, an empty name becomes "Item",
and the base name is cut at 80 characters, then to at most 200 UTF-8 bytes by whole characters (room for a
suffix, the extension, `.meta.json` and an iCloud placeholder's dots within a 255-byte name). A name already taken
in the folder gets ` 1`, ` 2`, … before the extension. A name counts as taken when the file, its sidecar, or the
iCloud placeholder of either is there (`BoxesPaths.isTaken`), so a new file never adopts an orphan sidecar.

Items named by their moment use `yyyy-MM-dd`, `yyyy-MM-dd'T'HH-mm-ss` (hyphens in the time,
because a colon is not safe), and for shared things `yyyy-MM-dd HH-mm <title>` with the title cut
at 60. All in the device's time zone.

### Writing

Every write is atomic: write beside the target, then rename over it. A half-written sidecar never
exists. The Swift code also coordinates each write (`NSFileCoordinator`), because the app and its
Share Extension write the same folder at once; another platform needs the atomic rename and
nothing more. A new item is written sidecar first, then the file, so a reader never meets a new file alone and
infers a sidecar of its own; a sidecar without its file is not an item. Moving an item moves the file, then its
sidecar. A reader may therefore meet a moved file without its sidecar for a moment, and must not conclude that it
has none (§5 says what it does when the sidecar really is missing).

A Box may carry questions of its own: `.questions.json` in its folder, an array of `{"id", "expression", "count"}`
(`expression` a set expression as a class's `definition`, §4; `count` how many it found when last looked at). It is no item.
In a package it is `questions.json` beside the relations; unpacked, the questions the Box has not (by `id`) are added. An entry
a reader cannot read is kept as it is.

A Box is its path (§9), and also has a stable id: `.box.json` in its folder, `{"id": "<uuid>"}`, written by a reader
that writes the first time it meets the Box. It moves with the folder, so a link to a Box (`souvenance://box/<path>?id=`)
finds it after a rename anywhere; the path is the fallback. A `.mem` carries it as `memory.json`'s `id`, and a Box
received for the first time takes it, unless a Box here has it already. A Box copied in the Finder copies its id: the
one created first keeps it, the copy gets a new one. A `.box.json` that does not read, or that iCloud has
not downloaded, is left as it is: the Box waits for its id.

The same file may hold `vocabularies`, an array of `{url, name, license}`: the vocabularies the Box uses,
with the name and license each had when it was last read, which say what the Box may add to it. The Box uses a
vocabulary also when only its items and rows say so (`vocabulary`, §4 and §9): a received Box, whose `.box.json` does
not travel, reads its name and license again when it is refreshed.

The same file may hold the Box's `license`: the terms on which others may reuse what its author made, a URL such as
`https://creativecommons.org/licenses/by/4.0/` or a sentence. A Box without one falls under the nearest Box above it
that has one; none anywhere is all rights reserved. A writer keeps every field of `.box.json` it does not change (a
copy that gets a new id keeps its license). Packing copies the license the Box falls under into `memory.json`
(§10); unpacking writes it into the receiving Box's `.box.json`, also when the Box was received before: the sender's
newer terms, or none, replace the old. A sub-Box's own license does not travel in a package: on the other side it
falls under the Box's.

The same file may hold what a catalogue asks of the Box, each optional and as its
author says it: `summary`, a text in the author's words on what the Box is; `language`, the language it is written
in, a BCP 47 tag (`nl`, `en-GB`); `subjects`, what it is about, an array of `{"name", "iri"}`, the `iri` optional, an
`http` or `https` URL that names the subject elsewhere (`http://www.wikidata.org/entity/Q46611`); `audience`, a text
on who it is for; `level`, the stages of education it is for, an array of ISCED 2011 levels, the integers 0 (early
childhood), 1 (primary), 2 (lower secondary), 3 (upper secondary), 4 (post-secondary non-tertiary), 5 (short-cycle
tertiary), 6 (bachelor), 7 (master) and 8 (doctoral); and `kind`, what it is, one of `course`, `reference`,
`collection`, `research` and `talk`. One that does not read so is absent, as any member that does not decode (§4): a
`language` that is no tag, a `kind` that is none of the five. Of a list the part that reads stays: a level outside 0
to 8 or a subject without a `name` is left out, a subject's `iri` that is no URL is, and what is said twice counts
once. A subject written as a string is its name, and one level written alone, not in an array, is that level.
Packing copies them into `memory.json` (§10) and unpacking writes them into the receiving Box's `.box.json`, as the
license; a sub-Box's own do not travel. box-cli reads them from `memory.json` and box-maker writes them there; the
Swift app keeps them in `.box.json` as they are written, also one it does not read, and asks them in its Export sheet.

## 3. Item types

The sidecar's `type` decides. The file name only matters when a sidecar has to be inferred (§5).

| `type` | Typical file | Payload | Notes |
|---|---|---|---|
| `note` | `.md`, `.markdown`, `.txt`, `.rtf` | none | |
| `class` | `.md`, as a note | none | A class: what things "are a" (§6, `instance_of`), and what "is a kind of" joins. Its text is its definition, its `title` its name, its `iri` its name elsewhere. A class is one before anything is one. A Box from before version 5 has its classes as notes: a reader takes as a class an item of this type, what something "is a", either end of "is a kind of", and what a relation list's row joins (§9). Never inferred from a name |
| `link` | `.md` holding the URL | none | `originalURL` holds the address. Never inferred from a name |
| `image` | `.jpg`, `.heic`, `.png`, … | `media` | A video file is also typed `image`; the app shows no video |
| `voice_memo` | `.m4a`, other audio | `audio` | |
| `person` | `.vcf`, `.vcard` | none | The vCard is the content. For a `.vcf` whose `BDAY` is a day with a year, the app shows it as the property "Born", over one in the sidecar, and does not write it there |
| `event` | `.ics` | none | The calendar file is the content |
| `place` | `<name>.place.json` | `place` | The sidecar holds the place; the file the same GeoJSON Feature with the item's `id`, kept as the sidecar says, so a GIS tool opens it. An older file holds only `{"id": "<item id>"}` |
| `data` | `.csv`, `.tsv`, `.json`, spreadsheets | none | Shown as a table |
| `pdf` | `.pdf` | `document` | |
| `sketch` | `<name>.sketch.png` | `sketch` | The PNG is a rendition anyone can open |
| `sheet` | `<name>.sheet.json` | `sheet` | A page of a Stack: the Sheet as JSON, shaped as one entry of a Stack's `sheets` (§9); its `id` is the item's. The Box's Stack is the order in `memory-stacks.json`; a Sheet not in it is reached through a card |
| `record` | `<name>.record.json` | none | An item that is only its `properties`. The file holds `{"id": "<item id>"}`, as a place's does; the sidecar holds the values |
| `file` | anything else | none | Also what an unknown `type` reads as |

## 4. The sidecar

`<file name>.meta.json`, in the same folder as its file. UTF-8 JSON.

The Swift writer prints it indented with sorted keys and does not escape `/`. None of that is
significant: parse it as JSON.

**Dates** everywhere in the format are ISO 8601 strings. The writer uses whole seconds and its
local offset: `2026-10-18T21:05:00+02:00`. A reader must accept any offset, `Z`, and fractional
seconds (`2026-03-01T09:30:00.250Z`). Compare dates as instants, never as strings.

| Field | Type | When missing | Meaning |
|---|---|---|---|
| `schemaVersion` | integer | read as 0, then treated as current | Written as 6 (5 before `vocabulary`, 4 before the type `class`, 3 before `iri` and lists of values, 2 before `properties`). Migrations key on the value read; none is needed from 3 |
| `id` | string | **a new random id at every read** | The item. A UUID; the app writes it in upper case. Always write it |
| `type` | string | `file` | One of §3. An unknown value reads as `file` |
| `title` | string | `""` | What the item is called; not the file name |
| `created` | date | **now, at every read** | The item's own moment: the date taken, the event's start, the recording. Not when it was added. Always write it |
| `modified` | date | `created` | Set by the writer on every save, but not for a tick on a course's Understood (§10, rule 6) |
| `sourceApp` | string | `Manual` | Free text: `Safari`, `Photos`, `Files`, … |
| `originalURL` | string | absent | Where a link points, or where a file came from |
| `iri` | string | absent | The item's name in the vocabulary or ontology it came from (an IRI: `http://www.wikidata.org/entity/Q11631`). The item keeps its own `id`; exports name it by that and say it is this too (`owl:sameAs`, a class `owl:equivalentClass`; `sameAs` in the RO-Crate; `skos:exactMatch`; `iri` in SQLite and Cypher). Make Records fills the item with this `iri` before one with its title |
| `vocabulary` | string | absent | The URL of the vocabulary (`vocabulary.jsonld`) the item was copied from: a class of a vocabulary the Box uses. Read-only in the Box; a refresh fills it again from there, found by its `iri`; one the vocabulary no longer has becomes the Box's own (`vocabulary` removed). The RO-Crate says `inDefinedTermSet` the URL, described once as a `DefinedTermSet`. A reader that does not know it shows the item as any other |
| `tags` | array of strings | `[]` | |
| `circle` | string | `all` | Reserved; only `all` is written |
| `note` | string | absent | The person's own note on the item |
| `media` | object | absent | For `image`. See below |
| `audio` | object | absent | For `voice_memo` |
| `place` | object | absent | For `place`; also on other items that happened somewhere |
| `document` | object | absent | For `pdf` |
| `sketch` | object | absent | For `sketch` |
| `actions` | array of objects | `[]` | What a tap does: the first is the chosen one, the rest are alternatives |
| `face` | string | absent | How it shows on a tile when the default is not wanted: `photo` or `name` (person), `table` or `glyph` (table), `player` or `glyph` (recording), `map` (place) and `date` (event) to refuse a borrowed image |
| `picture` | object | absent | An image this item borrows for its face (a person, a place, an event): `item`, the image's id, and an optional `crop` shaped as `media.crop`. The image may be in another Box; one that is not there reads as absent. Never written into the image's own sidecar |
| `dateAssumed` | boolean | absent | True while `created` is only the moment it was added |
| `dateChosen` | boolean | absent | True when the person chose `created` (Change date, Keep this date). A reader that shows an item on the day it happened rather than on `created` ("When it happened": a date in a note's text, what it is related to, its Box) never does so for this one. Nothing is computed from it otherwise |
| `stars` | integer 1–5 | absent | Old: a favourite, from before reactions made favourites. Read as one; never written (Bas, 2026-11-26). Any other number is dropped |
| `properties` | object: name → value | absent | Typed values: `"Days aloft": 8.1`. A value is a string, a number or a boolean; a date is a string in ISO 8601, a day as `1969-07-16`. Several values are a list of these, in order (`"Crew": ["Armstrong", "Aldrin", "Collins"]`); their row says `many` (§9), and a list under a row that does not stands too, as a value of the wrong kind does. The property row of that name says how to read it; without one a value reads as what JSON makes it. What is not one of these (an object, `null`) is dropped, the others stand; in a list, only such elements are dropped, and a list left empty is no value |
| `definition` | object | absent | A class's definition, what makes a thing one, as a tree: `{"class": id}`, `{"thing": id}`, `{"and": [..]}`, `{"or": [..]}`, `{"not": x}`, `{"oneOf": [ids]}`, or a quantifier (as a relation's `quantifier.kind`) as the key of `{"relation": rowID, "to": x, "n": 3}`. A question adds `{"property": {"name", "op": "is" | "less" | "more" | "between" | "contains" | "empty", "value", "to"}}` (numbers and dates by their order, `to` the far end of `between`; `empty`, "has no value", takes neither and holds for a thing the property is not set on, which any other comparison leaves undecided; OWL says it as `maxCardinality` 0, and the RO-Crate does not write an expression that holds one); a restriction's `relation` may be a row's id, a word, `type:<relation type>` for a built-in one, each read from the other end with `inverse:` before it; and without a model `item:<item type>` stands for a class and `item:title`, `item:tags`, `item:note`, `item:created` for a property's name. One that does not decode is absent (point 1) |
| `conditions` | array of the same | absent | What every member of a class meets beyond its quantified relations (OWL's `subClassOf` an expression) |

Payloads. A member marked **required** must be there when its payload is.

| Payload | Members |
|---|---|
| `media` | `width`, `height` (integers); `durationSec` (number); `exifDate` (date); `gps` = `{lat, lng}`, both **required**; `crop` = `{x, y, width, height}`, all **required**, each 0…1 of the picture from its top left; `text` (string: the text recognised in the picture; absent until it was looked at, `""` when it has none) |
| `audio` | `durationSec` (number); `transcript`; `transcriptLang` |
| `place` | A GeoJSON Feature (RFC 7946): `{"type": "Feature", "geometry": {"type": "Point", "coordinates": [lng, lat]}, "properties": {"radius", "name", "address"}}`, longitude first; the Point and `radius` (metres) **required**; `name`; `address`. The app writes a radius of 150, or for a place taken from the device's position (Place Here, Use Current Location) the fix's accuracy, at least 10. Read also in the shape before it (until 2026-11-27): `lat`, `lng`, `radiusM` (numbers), all **required**; `name`; `address`. Written only as GeoJSON. `media.gps` stays `{lat, lng}`: it describes the picture's file, not the item's place |
| `document` | `pages` (integer); `author`; `abstract` |
| `sketch` | `width`, `height` (integers), `paper` (string, the app writes `dots`), all **required**; `strokes` (base64 of the drawing in Apple's PencilKit form); `background` (the id of the picture it was drawn over) |
| an action | `kind`; `target` (the URL that performs it); `label` (the person's word, "Mobile") |

Action kinds: `open`, `call`, `message`, `facetime`, `facetime_audio`, `mail`, `directions`,
`maps`, `website`, `calendar`, `map`, `custom`, and the ones the app performs itself: `play`,
`view`, `share`, `print`, `add_to_calendar`, `edit_table`, `edit`, `sketch_on`, `edit_sketch`,
`shown_as`. An unknown kind reads as `custom`. An item of any type with an http(s) `originalURL` offers
`website` to it (where a picture came from); a `link` offers it for any address.

Four things a reader or writer on another platform must know:

1. **A member that does not decode is read as missing.** A payload without a required member, a
   date that is not a date, a number where a string belongs: that member gets its default from
   the table and the rest of the sidecar stands. The item keeps its id. A payload is one member:
   a `place` without its radius (`radius` in GeoJSON, `radiusM` before it) is dropped whole. The bad value stays in the file until the item
   is next saved, and is gone after that. Write whole payloads or none.
2. **A sidecar that exists is never replaced by an inferred one.** One that is not a JSON object
   at all (cut off, empty) is left exactly as it is, and its file is no item until the sidecar
   can be read. Inferring (§5) is only for a file that has no sidecar file. A reader that wrote a
   fresh sidecar over one it could not read would give the item a new id for good, and every
   relation to it would dangle. A sidecar that reads but has no `id` is given one, written to it once by a
   reader that writes: a new id at every reading would lose the item's relations as well.
3. **Unknown members are read past and lost on the next write.** The Swift writer encodes only
   the fields above. A field added on one platform alone disappears as soon as an iPhone edits
   the item. Adding a field means a new schema version on every platform.
4. **`sketch.strokes` can only be made and edited on Apple platforms.** Others show the PNG, treat
   the item as a picture, and must carry `sketch` through unchanged.

Points 1 and 2 are what a reader must do, and no licence for a writer: write every sidecar whole, valid and
atomically. (Test builds up to 46 wrote an inferred sidecar over one they could not read, which gave the item a new
id; that is why the rule is spelled out.)

## 5. A file without a sidecar

Files arrive without one: dropped into the folder in the Files app, unpacked from a zip. The
reader infers a sidecar and writes it, so the file is an item from then on. Only when there is no
sidecar file at all: one that is there, readable or not, is never written over (§4).

| What | Rule |
|---|---|
| `type` | By name: `.place.json` is `place`, `.sketch.png` is `sketch` and `.sheet.json` is `sheet` (the whole ending, not the last extension; a Sheet keeps the `id` in its JSON and its name without `.sheet`). Then by extension: `md`, `markdown`, `txt`, `rtf` → `note`; `ics` → `event`; `vcf`, `vcard` → `person`; `m4a` → `voice_memo`; `csv`, `tsv` → `data`. Otherwise by what the system says the file is: a contact, a calendar file, a PDF, a picture or video (`image`), audio, a table or JSON (`data`), text (`note`), else `file` |
| `title` | The file name without its extension, then improved: a person's name from the vCard (`FN`); an event's `SUMMARY`; for a note that is not RTF, its first line that is not empty, without leading `#` and at most 80 characters |
| `created` | The file's creation date, else its modification date. A picture's date taken wins; an event's `DTSTART` wins (without `Z` it is local time) |
| `dateAssumed` | True when the file is less than two minutes old and nothing better than the file date was found |
| `sourceApp` | `Files` |
| `media` | For a picture: its size, date taken and position, read from the file |

## 6. Relations

A relation ("edge") connects two items, or is a reaction on one. All relations of the whole
boxes folder live in `.boxes/`, in logs.

### The logs

- **One log per device**: `graph-<device>.jsonl`. A device writes only its own. Its id is a
  lower-case UUID kept outside the boxes folder (the app keeps it in its shared preferences), so
  it does not travel with a synced folder. Two devices never write the same file, so a synced
  folder never has a conflict here.
- **Every reader reads every log**: all files named `graph-*.jsonl`, and `graph.jsonl`, the single
  log of the first versions.
- **A log is UTF-8, one JSON object per line**, each line ended by `\n`. It is only ever appended
  to. The writer prints each object compactly with sorted keys.

A line is one of three things:

| Line | Shape | Meaning |
|---|---|---|
| A relation | The members below, plus `written` | A new relation, or a newer version of one with the same `id` |
| A deletion | `{"created": <date>, "deleted": "<relation id>"}`, both members required | That relation is gone, for good, whichever log it was in |
| Anything else | | Skipped. One bad line never stops a log being read |

### A relation

| Member | Type | When missing | Meaning |
|---|---|---|---|
| `schemaVersion` | integer | 0 | Written as 6, as a sidecar is (3 before lists of values, 2 before `properties`) |
| `id` | string | the line is skipped | The relation. Never reused |
| `from` | string | the line is skipped | The id of the item it starts at |
| `to` | string | absent | The id of the other item. Absent for a reaction |
| `types` | array of strings | built from `type` | Everything the relation is, the first being the primary one. Never empty when written |
| `type` | string | `related` | The primary type again, for readers of version 1 |
| `qualifiers` | object: type → array of ids | none | Links from the relation itself to other items: "with Anna, **at** St Ives". A single id instead of an array is accepted |
| `emoji` | string | the primary type's emoji | How it is drawn. For a reaction, the reaction |
| `created` | date | now, at every read | When the relation was made. Always write it |
| `note` | string | absent | |
| `label` | string | absent | The person's own word for it ("is the way to"). Absent, the type's words are used |
| `relation` | string | absent | The `id` of the row of the relation list the word came from (§9). The word is still written in `label`: a reader without the list shows it as it is. The app rewrites `label` and `inverse` when the row changes |
| `inverse` | string | absent | The word read from `to` ("commanded" beside "has commander"). Absent, `label` is pointed back ("← has commander") |
| `rating` | integer 1–5 | absent | How it is felt, 1 very negative to 5 very positive. Any other number is dropped |
| `properties` | object: name → value | absent | Typed values on the relation itself, as on an item (§4): `"EVA minutes": 151`. A property row whose `domain` is a relation row's id is one of these |
| `quantifier` | object | absent | Between two classes only: what the relation says of every member of `from` (an OWL restriction). `kind` **required**: `some`, `only`, `value` (to a thing), `atLeast`, `atMost`, `exactly`; `n` (integer) with the last three. A class's `only` relations of one word together are their union. A reader that does not know it sees a relation between two classes |
| `written` | number | `created` | Seconds since 1970, with fractions: when this line was appended. Only in the logs, never in a package |

| Type | From → to reads | To → from reads | The other end must be |
|---|---|---|---|
| `contains_person` | shows | is in | a person |
| `at_place` | is at | is the place of | a place |
| `at_event` | is part of | includes | an event |
| `is_source_for` | is the source for | is based on | a note or a sketch |
| `related` | is related to | is related to | anything |
| `with_person` | is with | is with | a person |
| `parent_of` | is parent of | is child of | anything |
| `instance_of` | is a | has the example | anything; it is thereby a class |
| `subclass_of` | is a kind of | has the kind | anything; both ends are classes |
| `cites` | cites | is cited by | anything; a Source most often |
| `reacted_with` | (a reaction) | | nothing: it has no `to` |

The last column is what the app's editor offers. A reader does not check it.

**A value's source.** A `cites` relation from an item may say which of its values it is the source of, in its
`properties`: `property` (the name of the item's property), `address` (where the value was read: the page, or the
Wikidata item, `https://www.wikidata.org/wiki/Q155`), `read` (the day, `2026-12-18`) and `year` (an integer, the year
the value applies to, when it changes over time). Its `to` is the Source the address belongs to: the app's Box maker
writes one relation a value it took from a page or from Wikidata, all of Wikidata's to one Source. A value with no such
relation was not read from a source (the maker's model gave it). These are plain relation properties: a reader that
does not know them shows an ordinary `cites` relation, and nothing changes shape (Souvenance's
`Design/QualityGates.md`, source per value, 18 December 2026).

Reading a relation: unknown values in `types` are dropped; if none is left, `type` is used when
it is known, else `related`. A relation the person named themselves is `related` underneath, with
their word in `label`.

### Merging the logs

1. For each relation id, across all logs, **the version written last wins**: the greatest
   `written`, where a line without one counts as written at its `created`.
2. With equal `written`, the later line in the same log wins; between two logs, the one whose
   file name sorts later.
3. **A deletion in any log removes the relation**, whatever was written before or after.
4. The result is ordered by `created`, then by log name, then by line.

An end that points at an item which is not there (deleted, or not synced yet) does not remove the
relation. It stays in the result, and views leave it out until the item is there.

### Writing

- A new relation: append one line to this device's log.
- A change: append the whole relation again with a new `written`.
- A deletion: append a deletion line.
- Tidying (`GraphStore.compact`, at most once a day) rewrites this device's log only: its own versions that still
  win, and each of its deletions once, however old (a log iCloud has not delivered yet, or a received Box sent
  again, may still hold the relation). A log it cannot read, or one iCloud has not downloaded, stops it;
  it is never taken for empty. Its own version that wins is the one written last, not the last line. Never
  touch another device's log.
- The legacy `graph.jsonl`, when found, has its lines appended to this device's log and is then
  removed. Two devices doing so at once is harmless: equal ids merge.

## 7. Search

One function, `Node.matches`, used everywhere. A query finds an item when it occurs, ignoring
case, in one of: `title`, `note`, `originalURL`, the tags joined by spaces, the file name,
`media.text`, `audio.transcript`, and the text values of `properties` joined by spaces (numbers, dates and booleans
are not searched).

- Accents count: `CAFÉ` finds "Café Zeezicht", `cafe` does not.
- The file's own content is not searched. A note is found by its title and its `note`, not by its
  body.
- An empty query finds everything.
- Results come newest first: by `created`, then by id, both descending.

## 8. The index

Built in memory when the folder is opened: every item with its sidecar, every live relation, every
folder. Two orders are part of the behaviour: all items newest first (as in search), and the items
of one folder by file name the way a file browser sorts ("File 2" before "File 10").

Souvenance keeps a cache of it in the device's own Caches, outside the boxes folder: synced, it was
megabytes uploaded after every edit. An `index-<device>.json` an older build left in `.boxes/` is
derived, may be deleted at any time, and another platform need not write one.

## 9. The rest of `.boxes/`

All JSON, written whole by one writer at a time. Keys that say "Box" are the Box's relative path;
a Smart Box uses `smart:<its id>`. A missing file, and a missing key, mean "the default". When a
Box is renamed or moved, every file keyed by path is re-keyed with it. A deleted Box's entries wait under
`trash:<its trash entry>` (`trash:folders/<name>`), so a new Box of the same name starts clean; Put Back keys them
to the Box again, and they go when the entry leaves the Trash for good.

The files are read entry by entry: an entry this build cannot read (a newer build wrote it, on another device) is
kept as found and written back beside the others, never dropped. A file that is not JSON at all is copied to
`<name>.unreadable.json` before anything is written over it. The app reads them all again on every reload, so a
change another device made arrives without a restart.

| File | Shape | What it is |
|---|---|---|
| `memory-views.json` | Box → `story`, `board`, `gallery`, `map` or `list` | The view a Box opens in. Shelves, the default, is an absent key. `board` is the Stack. A stored `graph` (the Graph moved to Connect) reads as the default. A key `kind:<Box>/<kind>` is the view of one kind of a Box's items opened from its shelf (`photos`, `people`, `places`, `dates`, `notes`, `links`, `voice`, `sketches`, `files`, `records`, `sheets`) |
| `memory-thumbs.json` | Box → item id | The picture on a Box's cover |
| `memory-reactions.json` | Box → array of emoji | Reactions on a Box. A Box is a path, not an item, so they cannot be relations |
| `memory-films.json` | Box → array of item ids | The Box's film, in the order picked. Absent, the first six pictures by date play. An empty array: the film is taken off the Box's Story (Remove); the first six still play elsewhere |
| `memory-stacks.json` | Box → array of item ids | A Box's Stack: its `sheet` items, in the order they are leafed through. Absent, the Stack is the automatic one, made each time and never saved |
| `memory-decks.json` | Smart Box → Stack | A lens's Stack, which has no folder for Sheet files (a Box's lives in its Sheets). The Stack: `background` (`paper`, `cream`, `grey`, `black`) and `sheets`, each with `id`, `template` (`cover`, `one`, `two`, `three`, `four`, `words`, `end`, `board`, `hidden`), an optional `date`, and `cards`: `id`, `node` (an item id) or `text`, a template `slot` or a place on the 12 × 8 grid (`x`, `y`, `w`, `h`), an optional `shownAs` (`face`, `caption`: `none`, `title`, `date`, `title_and_date`; `frame`: `none`, `print`, `rounded`), and an optional `goesTo`, a `souvenance://` place a tap on the card opens; and an optional `live` on a text card (a live card: `kind` `chart`, `figure`, `question`, `verdict` (whether the columns `x` and `y` go together), `records` (the class's table), `figures` (its statistics), `relations` (the relations of the item `at`, as sentences) or `sentences` (the model of the Box whose id is `box`), the class's item id as `type`, a column `x` and for a chart `y` as `p:<row id>` or `r:<row id>`, a chart's `form` (`dots`, `bars`, `line`, `box`), a `figure` such as `median`, a `question`, a set expression whose first part is the class, and for `records` its `columns` (column ids in order), `sort` (a column id) and `descending`): the card is drawn from the Box when shown, and its `text` is what it said when made, which a reader that does not draw live cards, or does not know the `kind`, shows instead. A Box with a Stack of its own may hold `Stack.html`, an ordinary item whose sidecar has `sourceApp` `Souvenance Stack`: the Stack as a page without a script, rewritten by the app when the Stack changes; a reader may show it as a file or leave it alone, and need not write it |
| `memory-boards.json` | Box → `{zoom, cards: {item id: {x, y, z}}}` | Where the cards of the older Board sit |
| `relation-labels.json` | top-level Box, or `""` for Settings → array of `{id, emoji, label, type, hidden, inverse, domain, range, parent, value, unit, preset, required, follows, many, choices, symmetric, transitive, functional, iri, vocabulary}` | The relation words the editor offers; a sub-Box uses its top-level Box's list. A Box's list is its own, in its own order: Settings' list is only where a new Box starts. The standard rows (those with a built-in `type` and its word) it lacks follow, as they come; one marked `hidden` does not apply in the Box. "Is a" and "is a kind of" (`instance_of`, `subclass_of`) are never hidden: a model is made of them. `hidden` marks a row deleted in the Box, kept so the merge with Settings does not bring it back. A row without `type` is the person's own. A row is also the definition of the relations made from it (their `relation`): `inverse` is its word read backwards, `domain` and `range` the ids of the class items it joins, `parent` the id of the row it is a kind of. All four optional. A relation row may say how its relations behave, each `true` or absent: `symmetric`, it reads the same both ways ("is married to"); `transitive`, it passes along ("is part of": a room of a house of a street is part of the street); `functional`, an item has it to one other at most ("was born in"). Exports say them as OWL's `SymmetricProperty`, `TransitiveProperty` and `FunctionalProperty`. A row with `value` is a **property row**, not a relation: `value` is `text`, `integer`, `number`, `date`, `yes_no`, `link` (a web address: text with a scheme, `https://…`, `mailto:…`) `choice` (text, one of the row's `choices`, an array of strings in the order offered), or one of five written as a string that says more than text: `decimal` (`"12.50"`: an optional `-`, digits, and digits after a point; exact, never a JSON number), `money` (the same, the row's `unit` its currency, `EUR`), `time` (`"09:00"` or `"09:00:30"`, 24 hours), `duration` (ISO 8601 with days and smaller, `"PT2H30M"`, `"P3D"`) and `network` (an IPv4 or IPv6 address, alone or with its prefix, `"10.0.0.0/8"`, or a MAC address, `"08:00:2b:01:02:03"`; lower case) (another word still makes a property row, read as text; a reader that does not know one of the kinds written as a string reads the value as text, which is why they raise no version), `domain` the class whose members have it, `unit` a word shown beside the number, `required` true when a member of `domain` should have it, `preset` the value a new member starts with (a template's answer), `follows` (on a property of relations, whose `domain` is a relation row's id or a built-in type) the name of a property of the item at the relation's `to` end: a writer that keeps it copies that value onto the relation when the relation is made and when the value changes, and a reader that does not know it sees an ordinary property ("Child born" follows "Born"), `many` true when a member may have several values (a list, §4). It is never offered for a relation. Any row may have `iri`, its name in the vocabulary it came from: exports keep the row's `urn:uuid:` and say it is this too (`owl:equivalentProperty` in the OWL and in the RO-Crate, `skos:exactMatch` in SKOS, `iri` in SQLite and Cypher), and Make Records takes the row with that `iri` before one with its word. A row with `vocabulary` (a URL) was copied from that vocabulary, as an item can be (§4), and is exported and refreshed as one |
| `reaction-emojis.json` | array of emoji | The reaction palette |
| `smart-memories.json` | array of Smart Boxes | Each: `id`, `name`, `emoji`, `folder` (the Box it lives in), `matchAll`, `rules` (each with an `id`; `field`: `type`, `title`, `tag`, `note`, `created`, `memory`; `op`: `contains`, `not_contains`, `before`, `after`, `within_days`, `is_in`, `is_not_in`; `text`, `types`, `date`, `days`), an optional `interval` (`preset`: `calendar_year`, `school_year`, `custom`; `start` and `end` as `YYYY-MM-DD`, inclusive), `note`, and for a question kept in Ask `question` (a set expression, §4's `definition`: the items that are its first class and meet the rest, asked before the rules) with `answered` (how many it found when last looked at). A reader that does not know `question` must not show the Smart Box as matching everything |
| `memory-ids.json` | package id → Box | Which Box a package was unpacked into, so that a newer package merges into it (§10) |
| `example.json` | `{folder, nodeIDs, welcomeNodeID, installed, project}` | What the first launch installed ("Summer by the sea"; `project` is the Box "Apollo Moon flights" was unpacked into), so it is installed once and can be removed |
| `index-<device>.json` | see §8 | Derived |

The Stack, the film, the cover and the relation words are the person's work and should survive a
move to another device. The view and the card layout are preferences. A first version on another
platform may leave all of them alone: read none, write none, and never delete what is there.

### Trash

Deleting moves; nothing is removed for 30 days.

- An item goes to `.boxes/trash/<item id>/`: its file, its sidecar, and a hidden `.origin.json` =
  `{"relativePath": "<where it was>", "trashed": <date>}`. An id that is in the trash already gets a folder of its
  own, `<item id> 1`.
- A Box goes to `.boxes/trash/folders/<name>/` with `.boxes/trash/folders/<name>.origin.json` =
  `{"folder": "<where it was>", "trashed": <date>}` beside it.
- Putting back uses the origin; if the name has been taken since, a free one.
- An entry older than 30 days (its `trashed`, else the folder's date) may be removed for good.

## 10. The package: a Box as one file

`<Name>.mem` is a zip of one Box. It is how a Box is sent, backed up and handed to another
platform.

```
Weekend in Zeeland.mem  (a zip)
└── Weekend in Zeeland/            one top-level folder: the Box
    ├── …files and sidecars…       sub-Boxes as sub-folders
    ├── memory.json                {"id", "name", "exportedAt", "madeBy", "email", "orcid",
    │                              "affiliation", "ror", "license", "address", "summary",
    │                              "language", "subjects", "audience", "level", "kind"}
    ├── relations.jsonl            the Box's relations, one per line, without "written"
    ├── relation-labels.json       the Box's relation list: the rows with a word of their own (property rows
    │                              and hidden rows among them), an array as in §9
    ├── stack.json                 the Stack's order, an array of Sheet ids, when it has one;
    │                              the Sheets themselves are among the files
    └── film.json                  the film: an array of item ids, when one was made
```

- **`memory.json`**: `id` is the package's own id and stays the same every time the same Box is
  exported; `name` is the Box's name; `exportedAt` a date; `madeBy` the sender's name (the Swift app asks for it
  before any Box goes out); `email` and `orcid`, optional, how to reach the sender: an address, and an ORCID iD
  written as its URL, `https://orcid.org/0000-0002-1825-0097`; `affiliation` and `ror`, optional, the organisation the
  sender belongs to (a school, a museum, a university): its name, and its ROR ID written as its URL,
  `https://ror.org/04pp8hn57` (https://ror.org, the open identifier for organisations), only beside a name. All of
  these are as the sender gives them: nothing checks them, and a reader shows them as the sender's word. `license` the license the Box falls under (§2), when there is one: a URL such as
  `https://creativecommons.org/licenses/by/4.0/`, or a sentence. Absent is all rights reserved; the RO-Crate export
  carries it on its root. `address`, optional, where the Box is on the web: an `http` or `https` URL of a folder,
  without query or fragment (`https://example.org/boxes/apollo/`; a reader adds a missing last slash, and takes
  anything else as no address). The RO-Crate export of such a Box names every item, row and relation
  `<address>#<id>`, the id in lower case (a row's inverse `<address>#inverse-<id>`), in place of `urn:uuid:<id>`,
  and says the address as its root's `url`. The Box id stays a `urn:uuid:`. Written by `box-cli web`; the Swift app
  does not read it yet, and drops it when the Box is unpacked.
  `summary`, `language`, `subjects`, `audience`, `level` and `kind`, each optional: what a catalogue asks of the Box
  (§2), read as said there. The RO-Crate export says them on its root in schema.org's words (`description`,
  `inLanguage`, `about` with the names again as `keywords`, `audience`, `educationalLevel`, `learningResourceType`),
  beside the day of `exportedAt` as its `version` and the links the Box cites as its `citation`.
- **`relations.jsonl`** holds the relations whose two ends are both in the Box. Reactions and
  relations into other Boxes stay behind.
- **`relation-labels.json`** is optional. Unpacked into a new Box it becomes that Box's own list; a Box that has
  a list of its own keeps it.
- **The zip** uses stored and deflate entries only: no zip64, no encryption. Entry names are UTF-8, and say so
  (general purpose bit 11, `ZipReader.markNamesUTF8`); a reader takes them as UTF-8 also when the bit is not set,
  as packages made before Build 68 and by the Finder do not set it.
- **Making one** refuses a Box the unpacking below would refuse (rule 1: the sizes and the number of entries),
  so what is sent can be opened.
- A package also arrives as `.zip`, and as `.bin` when its bytes are a zip (some apps rename it).
- `deck.json`, the Stack of packages from before Stacks were Sheet files, is skipped on unpacking.
- `ro-crate-metadata.json` and `ro-crate-preview.html`, the Box as an RO-Crate so it reads without the app, are
  derived: the Swift app writes them into every package it makes (`ROCrate`), `box-cli` into a Box it exports or packs
  (`box-cli-plan.md` §6.3; the two agree after JSON parsing), and both are skipped on unpacking, in a sub-Box too.
  So are the viewer beside them: `index.html` at the Box's top when it carries the viewer's mark
  (`<meta name="generator" content="Souvenance Box viewer">`; a Box's own `index.html` is an item, and gets no viewer),
  and the folder `ro-crate-preview_files/`. The
  folder inside the zip is the RO-Crate's root, as in RO-Crate's own `.eln` example.
- The Share Extension never unpacks a package: it puts it in `.boxes/waiting/`, and the app unpacks it whole.

### Unpacking

1. Refuse it when the archive is over 2 GiB, would unpack to over 2 GiB, has more than 10,000
   entries, has an entry over 512 MiB (one entry is inflated in memory whole), or has an entry larger than 1 MiB
   that expands more than 100 times (`ZipReader`). All of it is checked from the central directory before anything
   is written. A package comes from outside and is not trusted. Entry names with `..` or `.` parts lose them.
2. Ignore `__MACOSX/` and every entry whose name starts with `.` (a Mac adds `._<name>` entries).
3. The single top-level folder is the Box. Without one, the Box is named by `memory.json`, else
   by the file.
4. A package id seen before, whose Box still exists, merges into that Box. Otherwise a new
   top-level Box is made, named `<name>`, or `<name> - <madeBy>` when it is signed, so it seldom
   collides with the receiver's own; a name still taken gets ` 1`, ` 2`, … and never merges into the Box that has
   it. The app may refuse a new Box (the free limit).
5. Each file becomes an item with its sidecar, in the same sub-folder. A file without a sidecar
   gets an inferred one (§5). The package's own files (`memory.json`, `stack.json`, `relations.jsonl`,
   `relation-labels.json`, `film.json`, `deck.json`) are no items at the top level only: in a sub-folder a file of
   that name is an item, and a writer sends a top-level item of such a name under another (`stack 2.json`).
6. An item is skipped when a file with the same extension, size and bytes is already in the boxes. One whose id
   is already in the Box being unpacked into is updated in place, file and sidecar, when the package's `modified`
   is later than its own: a Box sent again updates its items, and never over a later change made here. A new item
   keeps the package's `modified` (unpacking is not a change), so the sender's next change still reads as later. An
   id that is in another Box is skipped. Unpacking the same package twice adds nothing.
   A course's yes/no property **Understood** (the word in any of the app's languages) is the learner's own tick: setting
   it leaves `modified` as it was, so the teacher's next version still arrives, and a yes on either side stays yes,
   whichever version is the later one.
7. A received item's `actions` are kept only where they lead where the item itself leads: a
   "call" that points at a web page, a custom link, and a website that is not `https` are
   dropped. On an item that is not a `link`, the website of its `originalURL` is never the first action (the tap):
   the item's default action is put before it.
8. A relation is added when both its ends are in the Box it was unpacked into (just unpacked, or there already);
   one that names items elsewhere in the boxes adds nothing. One that is there already under
   the same id is replaced by the package's when the two differ, unless it was written here after the package's
   `exportedAt`: a Box sent again updates its relations, and never over a later change made here. A relation from
   a package is written with `written` = `exportedAt` (never later than now). One the receiver deleted stays
   deleted (§6).
9. The Stack is kept for the Box. The film and the relation list are kept unless the Box has its own already. A
   received Box without a view of its own opens as its Stack when it brings one, and else as its Story.

When a sender strips locations, sidecars lose `place` (a place item keeps its own) and `at_place`
relations are left out. Other platforms should offer the same.

## 11. The fixtures

`README.md` lists the files. In short:

| In this repository | What |
|---|---|
| `boxes/` | A boxes folder: four mock Boxes and "Format corner cases" (129 items, 138 live relations in all) |
| `mem/` | The four mock Boxes as packages |
| `expected/index.json` | What the Swift core reads from `boxes/`: folders, the license each Box falls under, items, relations, the results of fourteen searches, what it infers for the file without a sidecar, and the file whose sidecar it cannot read |
| `expected/mem.json` | What unpacking each package into an empty folder gives, its license among it |
| `expected/<name>.ro-crate-metadata.json` | The RO-Crate export of each package, made by `box-cli` (`box-cli-plan.md` §6.3) |

"Format corner cases" holds one case for each rule that is easy to get wrong:

| Case | In the fixture | Must read as |
|---|---|---|
| A sparse sidecar | `Plain note.md`: only `id`, `type`, `title`, `created` | Every other field at its default |
| A chosen date | `Café Zeezicht.md`: `dateChosen` | As written |
| A date with fractions, in UTC | `Ferry timetable.md` | The same instant |
| Members that do not decode | `Broken payload.md`: a `place` without `radiusM`, `stars` as a word, a `modified` that is not a date | Its id, title and tags as written; no `place`, no `stars`, `modified` equal to `created` |
| A GeoJSON place without its radius | `Lost buoy.md` | No `place` |
| A place in GeoJSON, and one before it | `Lighthouse.place.json` (a Feature, in the sidecar and the file); `Harbour.place.json` (`{lat, lng, radiusM}`, its file only the id) | Both as places; written back as GeoJSON |
| A sidecar that is not JSON | `Torn sidecar.md`, its sidecar cut off in the middle | Not an item; listed as `unreadable`; the sidecar left as it is |
| An unknown type | `Hologram.xyz`, `"type": "hologram"` | `file` |
| An unknown action kind | `Departure board.png`, `"kind": "teleport"` | `custom` |
| Every payload | The picture, recording, PDF, place and sketch | As written |
| A borrowed face | `Harbour.place.json`: `picture` is the photo `Departure board.png`, with a crop | As written |
| A Sheet | `Ferry times.sheet.json`, the Box's whole Stack in `.boxes/memory-stacks.json` | An item of type `sheet`, found by its title |
| A Box id and license | `Format corner cases/.box.json` | The Box's `id` and its `license`, never an item |
| A sub-Box | `Inside/Nested note.md` | Folder `Format corner cases/Inside`, under the Box's license |
| A hidden file | `.hidden.md` | Not an item |
| A file without a sidecar | `Loose note.txt` | Not in the index until inferred: a `note` titled "A heading becomes the title" |
| An older version in another log | The 📍 relation, also in log b with an earlier `written` | The 📍 version |
| A newer version in another log | "lunch after", in log b with a later `written` | The log b version |
| Properties of each kind | `Crossings.csv`: a number, a whole number, a boolean, a day, a list of two, and a list with an object in it | As written; the object dropped from its list |
| A name from elsewhere | `Crossings.csv`: `iri` | As written |
| A class before anything is one | `Ferry.md`, type `class` | As written: a class with no members |
| A relation made from a row | "is the heart of": `relation`, `inverse`, and `properties` with a list among them | As written |
| An "is a" | The `instance_of` relation of log a | As written |
| A deletion in another log | The `is_source_for` relation of log a | Gone |
| A reaction | 🔥 on the picture | A relation without `to` |
| An own word, a rating, a qualifier | "is the way to", 4, at the Harbour | As written |
| An unknown type and a rating of 9 | 🔮 | `related`, not rated |
| A known and an unknown type together | The recording at the Harbour | `at_place` only |
| A line that is not JSON | In log b | Skipped |
| An end that does not exist | The relation to the zero id | Kept |
| A relation into another Box | The picture → Mila | Kept; not in a package of either Box |
| Version 1 lines | `graph.jsonl`: one `type`, no `types`, no `written`, a qualifier as one id | `types` of one, written at `created`, the qualifier as an array |
| Accents and case in search | `CAFÉ`, `cafe` | One hit, none |

What the fixtures do not hold: a package with `madeBy`, a Stack or a film (the Swift suite covers
them in `MemoryPackageTests`), the files of §9 other than `memory-stacks.json` (so no property rows: the properties
read as their JSON types), a `record`, the trash, and iCloud placeholders.

## 12. Changing the format

1. Decide it in a brief, not in code.
2. Raise `boxesSchemaVersion` when a sidecar or a relation changes shape, and add the migration
   where the old value is read.
3. Change this document.
4. Add the case to the app's `Scripts/mock-format.py`, run it on `boxes/`, and rewrite the record:
   `UPDATE_FIXTURES=1 swift test --filter GoldenFixturesTests` in the app's `Packages/BoxesCore`. Read the
   difference in `expected/` before committing it: it is the change, as every reader will
   see it.
5. Every other platform takes the new fixtures and passes them before it ships.

A reader should always accept the version before its own. A writer should never write a newer
shape than every reader in use understands.
