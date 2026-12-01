# Achievement sheet loader

The client fills the maps behind `_getAchievementSheetDataIcon`, `_getAchievementSheetDataPoint` and the maximum of
`_getAchievementRate` from the sheet `achievement`. The loader is a staged, resumable routine that a per-tick path calls. A call
that has to request a row returns without it. This page records the loader, the concrete classes behind its sheet accesses and the
three destinations. It does not name the sheet columns or give server behavior.

`STATIC` is read from instructions or data of the identified executable at the cited addresses. `MEASURED` is read from the
installed client resources by the method in [Installed definition and rows](#installed-definition-and-rows). `INFERRED` marks a
step that those reads do not state. `unknown` was not traced. The executable is the one that the
[player contracts](player-misc-native-contract.md#binary-and-method) pin.

## Trigger and stage order

All facts in this section are `STATIC`.

The per-tick routine `0x004DA680` calls `0x00578970` at `0x004DA948` with the object at its receiver `+0x510`. It reaches the call
only when its receiver bytes `+0x504` and `+0x54B` are 0, `0x00575740` returns false and the result of `0x00443E40` with the
arguments 2, 8 and 0 is not 4, 5 or 6. `0x00578970` returns early when its byte `+0x3B` is nonzero or `0x00CC9890` returns true.
Otherwise it calls `0x0076A9C0` at `0x005789F5` with the object at its `+0x14`. These conditions include no test of a script call
or a widget open for the sheet. The routine makes other calls before this one, and their effects were not traced. The run-time
values of these gates are `unknown`.

`0x0057A3C0` allocates the `0x28` byte loader object when that `+0x14` pointer is null and constructs it with `0x0076DBB0`.
The loader fields used here are these.

| Loader offset | Use |
| --- | --- |
| `+0x04` | Sheet manager. The loader returns at once when it is null. |
| `+0x20` | Highest row id taken in the current stage. The constructor and each completed flagged stage set it to 0. |
| `+0x24` | Done byte of the stage for the sheet `_worldMasterLogCategory`. |
| `+0x25` | Done byte of the stage for the sheet `command`. |
| `+0x26` | Done byte of the stage for the sheet `achievement`. |

The stages run in that order. A later stage `hamletDefScore` follows `achievement`. A call skips each stage whose done byte is set.
In each stage the loader asks manager vftable slot 1 for the sheet by name. It returns from the whole routine when the sheet is
null, when sheet slot 1 reports busy or when a row is not available. It therefore enters the `achievement` stage only after both
earlier stages have finished. After the `hamletDefScore` stage the loader clears the manager pointer at `+0x04`, so later calls do
nothing.

## Asynchronous row walk

The facts in this section are `STATIC`. The cache mode of this sheet also depends on its definition attributes, as
[Manager, sheet, cache and row classes](#manager-sheet-cache-and-row-classes) states.

The `achievement` stage pushes the literal at `0x00FD8618` at `0x0076ADE1`. It reads the dword vector that sheet slot 14 returns
as pairs of a start id and a count. It visits every pair in vector order and every id from the start through start plus count
minus 1. It has no row-id filter. Its one skip is an id that is not above loader `+0x20` by a signed compare.

For each other id it calls sheet slot 6. A null row ends the call at `0x0076AEFD` without advancing `+0x20`. A later call walks the
pairs again and resumes after the last id taken. For a returned row it stores the id at `+0x20`, calls row slot 2 before each of five
cell reads, releases the row through row slot 1 and calls the store routine `0x006F0F70` at `0x0076AF95`. After the last pair it
sets byte `+0x26` and resets `+0x20`.

Both early exits belong to an asynchronous load.

- Sheet slot 1 (`0x00CAF650`) reports busy while any block of the sheet has a nonzero dword at block `+0x20`. `0x00CC3730` increments
  it at `0x00CC37B2` when it issues a resource request, and the completion dispatch at `0x00CC39F0` decrements it.
- With the cache mode of this sheet, slot 6 returns a cached row only when its ready byte is 1. A cached row that is not ready gives
  null. For an uncached row, `0x00CAF6B0` calls `0x00CC3A90` on the block that holds the id and returns null on that same call.
  `0x00CC3A90` issues the request through `0x00CC3730`. When that refuses, `0x00CC37D0` appends the id to a vector at block `+0x24`.
- For a single-row response, `0x00CC3240` constructs the row entry, inserts it through cache slot 3 and then calls `0x00CB03A0`.

**Completion before a window read is not proved.** The loader can need further calls after each request. The number of calls and
ticks, the rows already cached when the stage starts and the eviction rule of `0x00CB03A0` are `unknown`. No wait on byte `+0x26`
was traced. The three map reads in [Destinations](#destinations) do not request or wait for a row. A key that has not been stored
answers the same as a key that the filter left out. A host that fills the maps completely before any script can read them makes its
own timing choice. This page does not show that retail had finished loading at that point.

## Manager, sheet, cache and row classes

These joins connect the loader call to a cell address. The class names are the RTTI names of the vftables. The routine and slot reads
are `STATIC`. The paragraphs below state the joins that are `INFERRED`.

| Object | RTTI class and vftable | Slots and routines on this path |
| --- | --- | --- |
| Manager | `Component::Excel::ExcelModule`, `0x01108C00` | Slot 1 `0x00C981D0` returns the sheet at map node `+0x60`, or null for an absent name or an empty row range vector. |
| Sheet | `Component::Excel::ExcelSheet`, `0x0110C6D4` | Slot 1 `0x00CAF650` busy. Slot 6 `0x00CAF760` row. Slot 14 `0x00CAF350` returns sheet `+0x44`. |
| Cache | `Sqex::Data::CacheMap<Component::Excel::ExcelEntry*>`, `0x0110C698` | Slot 3 `0x00CB1C90` insert. Slot 6 `0x00CA2B90` lookup. |
| Row | `CacheData` of that `CacheMap`, `0x0110C6C0` | Constructed in `0x00CB1C90` with the entry at `+0x0C`. Slot 1 `0x00CA29B0` release. Slot 2 `0x00CB1C80` returns the entry. |
| Entry | `Component::Excel::ExcelEntry`, `0x01108D24` | Constructor `0x00C9A810` stores the sheet at `+0x0C` and calls the decoder `0x00C9A6A0`, which sets the ready byte `+0x04`. |

For the manager, the three direct callers of `0x0057A3C0`, at `0x004D7ADA`, `0x004DB4E2` and `0x004DCF35`, use one application
object for both the receiver at `+0x510` and the manager argument read from `+0x174F8`. `0x0057A3C0` passes that argument to
`0x0076DBB0`, which stores it at loader `+0x04`. The store at `0x004DC187` writes `+0x174F8` from the third explicit argument of
`0x004DBF40`. AT-COMP-011 of the [auto-translate record](autotranslate-selection-contract.md#selected-candidate-production)
identifies that argument as the `ExcelModule`. Its full argument route is in the record `AT-COMP-011` of
[`manifests/autotranslate_wire_format_study.json`](../manifests/autotranslate_wire_format_study.json). `0x004DBF40` installs the
vftables of `Application::Main::RaptureElementContainer`. That the objects of the three callers and of `0x004DA680` are containers
built by it is `INFERRED` from their use of the same member offsets. The [spreadsheet
record](spreadsheet-native-contract.md#filename-lookup) records that the module map is filled with `ExcelSheet` objects built by
`0x00CB04B0`.

For the cache, `0x00CB04B0` reads the `cache` attribute and replaces a negative value with 10 at `0x00CB05D9`. A nonzero value
with a `type` other than `all` or `list` selects sheet mode 1. `0x00CB0140` stores the value at sheet `+0x3C` and builds the mode
1 backend through `0x00CB1BF0`, which installs `0x0110C698`. The constructor makes that call at `0x00CB08FA`. These are `STATIC`
reads of the code. That this sheet takes mode 1 also uses its [installed attributes](#installed-definition-and-rows) and the
`INFERRED` registration of that definition. With a nonzero `+0x3C`, sheet slot 6 jumps to `0x00CAF6B0`. For the response,
`0x00CC3240` passes the sheet at block `+0x08` to the entry constructor.

These are the paths of a sheet as constructed. `0x00CB0140` is also sheet slot 3. Later calls of that slot on this sheet were not
searched. The caller counts are direct `call` instructions, and the single store to `+0x174F8` is a search for that displacement.

## Installed definition and rows

The tracked inventory `xivl-client-data:manifests/sheet_inventory.csv`, row `achievement`, gives the definition resource
`0x01030598` with the source `game_schema`. The master document at resource `0x01030000` declares the sheet `achievement` with that
resource as its `infofile` (`MEASURED`). That the running client registers this definition is `INFERRED`. The load of the two
documents was not run.

The figures below are `MEASURED` on an installed client of version `2012.09.19.0001`. The two documents were decoded with
`decode_document` of `xivl-tools:tools/research/census_sheet_stack.py`. The definition resource has 790 bytes and SHA-256
`861c9af978eda15ccab2ab2083802ac85612f69989d3198b335242bf92f8ca0b`. It declares `mode="client"`, `column_max="20"`,
`column_count="10"`, `cache="-1"`, `type="none"` and no `param` attribute. It has one block with begin 100 and count 1983.

| Physical position | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `type` | `s32` | `s32` | `s32` | `s32` | `s32` | `s32` | `s8` | `s8` | `s32` | `s32` |
| `index` | 0 | 1 | 2 | 3 | 4 | 5 | 16 | 17 | 18 | 19 |

| Block resource | Id | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| Data | 16975257 | 25364 | `973a60388c776f73eaef063a3ee626cb475dc0f6bae283c1710f1b72888eb784` |
| Enable | 16975258 | 168 | `c51811b6f1a9a4afb49e44b2487ec86a0e1d9119490f2ccc0bfff18684f9cd33` |
| Offset | 16975259 | 7932 | `ac1fde3286136b962d4f9e74b77cc52446712f0dd50b0588385b01484b917e12` |

The enable resource is read as little-endian dword pairs of start id and count. The enable parser `0x00CC3590` appends the dwords
of its input buffer in order to the vector at sheet `+0x44` (`STATIC`). The installed resource holds 21 pairs with nonzero counts.
They are ascending and disjoint, hold 746 row ids and run from 100 through 2082 (`MEASURED`). The resume compare therefore skips no
row on a first walk of them. The individual pairs are not reproduced here.

The route from the block's data, offset and enable ids to the buffers that `0x00CC3590` and the row response `0x00CC3240` consume
was not traced. That those buffers carry the content of these three resources is `INFERRED`.

Reading each row at the declared widths gives 746 rows of 34 bytes and consumes the data resource exactly. The ids at which the
offset resource changes value are the same 746 ids.

## Column numbers

The loader passes the numbers 3, 5, 1, 2 and 4, in that read order, to `0x00C9A480` on the row entry. Such a number is a value of
the schema's `index` list. It is not defined as a physical position. The proof is `STATIC`.

1. For the `index` parameter at zero-based physical position `k` with value `n`, the `ExcelSheet` constructor stores the byte `k`
   at element `n` of the map at sheet `+0x14`. The map has `column_max` bytes and is first filled with `0xFF`
   (`0x00CB0642..0x00CB0664`, `0x00CB07CD..0x00CB0808`).
2. The `type` list fills the physical type array at sheet `+0x10` (`0x00CB0716..0x00CB0785`).
3. The entry decoder `0x00C9A6A0` reads the columns in physical order and writes column `k` to the four byte slot `4*k` of the
   storage at entry `+0x08`.
4. `0x00C9A480` returns the storage at entry `+0x08` plus four times the byte at element `n` of the map of the sheet at entry
   `+0x0C`.

The loader reads each of the five cells as a full dword. In the installed definition, columns 1 to 5 are all `s32` and their `index`
values equal their physical positions. That equality is a property of this definition and not of the accessor. None of the
installed values in these five columns is negative (`MEASURED`).

## Destinations

`0x006F0F70` receives the row id and then the values of columns 3, 5, 1, 2 and 4. It finds or inserts the row id through
`0x00725D10` and stores a signed dword. A row that fails a filter stores nothing in that map. All five maps are keyed by the row id.
The three destinations that a native reads with its argument unchanged are these (`STATIC`).

| Map | Column | Stored when | Reader | Native use | Rows stored from the installed sheet |
| --- | ---: | --- | --- | --- | ---: |
| `0x0134B5A8` | 4 | signed value above 0 | `0x006E7430` | `_getAchievementSheetDataIcon`, call at `0x00705DA8` | 746 |
| `0x0134B59C` | 2 | signed value above 0 | `0x006E73D0` | `_getAchievementSheetDataPoint`, call at `0x00705D48` | 600 |
| `0x0134B590` | 1 | see below | `0x006E7370` | Maximum of `_getAchievementRate`, call at `0x00705F10` | 746 |

For the maximum, the row ids `0x44A` through `0x450`, 1098 through 1104, store the constant 6 whatever column 1 holds
(`0x006F0FA7..0x006F0FDD`). Each other row stores column 1 only when it is above 0. All seven override ids are enabled installed
rows, and their installed column 1 values also equal 6. The last table column is `MEASURED` by applying these filters.

Each reader returns 0 for an absent key. The icon and point natives push that value, and `_getAchievementRate` pushes nil, nil for a
maximum of 0. The progress response also reads the maximum, as the [rate record](achievement-rate-consumer.md) describes. That the
values of columns 4 and 2 are an icon number and a point value is `INFERRED` from the native names.

The direct absolute references to the five maps are their static initializers and teardown routines, this store routine, the five
readers and a read of `0x0134B578` in the routine that holds `0x006EDDE7`. No other writer was found among those references.
Writes through a computed address are outside that search. `0x006F0F70` and `0x0076A9C0` each have one direct caller.

## Outside these sheet values

- **Title and item data need more than the sheet.** `0x006F0F70` stores column 3 in `0x0134B578` and column 5 in `0x0134B584`
  when nonzero. `_getAchievementSheetDataTitle` first passes its id through the executable switch `0x0070F910`, and
  `_getAchievementSheetDataItem` through `0x007101E0`. The results are the map keys. The switch contents are not published here, so
  reading these maps by the queried row id is not the client rule. See the
  [achievement natives](achievement-target-native-contract.md).
- **Category counts, category items and bits are not sheet-fed.** The count switch `0x0070DBB0`, the item routine `0x0070DC60` and
  the bit index switch `0x0070AB40` return executable constants and call no sheet access. The `achievement` stage calls only
  `0x006F0F70` to store values, so it writes none of these and sets no completion bit.

## Reproduction

Authenticate the program with [`VerifyProgramFileBytes.java`](../ghidra/VerifyProgramFileBytes.java) as described in
[`ghidra/README.md`](../ghidra/README.md#verifyprogramfilebytesjava). Then decode instruction listings from the verified bytes with
the route of the [binding map contracts](binding-map-native-contract.md#reproduction).

| Observation | Function or instruction VAs for `$Addresses` |
| --- | --- |
| Per-tick path and loader | `0x004DA680,0x00578970,0x0076A9C0,0x0076DBB0,0x006F0F70` |
| Loader and manager construction | `0x0057A3C0,0x004D7ADA,0x004DB4E2,0x004DCF35,0x004DBF40,0x004DC187,0x00C981D0` |
| Sheet and cache | `0x00CB04B0,0x00CB0140,0x00CB1BF0,0x00CAF650,0x00CAF760,0x00CAF6B0,0x00CAF350,0x00CA2B90,0x00CB1C90,0x00CB1C80` |
| Requests and entries | `0x00CC3A90,0x00CC3730,0x00CC37D0,0x00CC39F0,0x00CC3240,0x00CC3590,0x00C9A810,0x00C9A6A0,0x00C9A480` |
| Eviction and cache mode call | `0x00CB03A0,0x00CB08FA` |
| Readers and natives | `0x006E72B0,0x006E7310,0x006E7370,0x006E73D0,0x006E7430,0x00704690,0x00705D10,0x00705D70,0x00705DD0,0x00705E40,0x00705EB0` |
| Switches and the other map read | `0x0070F910,0x007101E0,0x0070DBB0,0x0070DC60,0x0070AB40,0x006EDDE7` |

No decompiled body or client resource is a tracked evidence dependency.
