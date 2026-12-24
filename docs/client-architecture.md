# Client architecture

Use these findings to interpret the Final Fantasy XIV 1.23b client from the
tracked catalog and direct analysis of client build 2012.09.19.0001. Each
section names its client, capture, runtime, or repository evidence. Catalog
claims use `BCS-Y` and `BCS-S` entries from
`manifests/symbols.json` and `manifests/structs.json`. See
[`ir-schema.md`](ir-schema.md) for how those entries join into the generated
IR. The [`manifests/README.md`](../manifests/README.md) documents the BCS-Y
(Receiver-name) versus BCS-S (Packet-name) naming boundary applied throughout.

## Wire dispatch

### S2C dispatch has five architectural patterns, not one uniform receiver registry

The synchronous zone-tick s2c path enters through the central dispatcher
`FUN_004DC690` (BCS-Y-0279, 3364 bytes), whose sole caller is the Map tick
handler `FUN_004E20A0` (BCS-Y-0314) - s2c dispatch happens on the main-thread
tick, not asynchronously. It reads the opcode at `*(short *)(packet + 2)` and
routes through a two-branch switch (high branch: opcodes `0x13E..0x1A8`; low
branch: opcodes `0x02..0x12D`) into five distinct dispatch patterns:

- **Pattern A - `*Receiver` classes.** Dozens of opcodes route to a
  `Network::<Name>Receiver` class whose `vtable[1]` is the `Receive` method,
  each an RTTI-confirmed type (event-shaped packets: KickEvent,
  ChangeActorXxxStat, scene events).
- **Pattern B - Element `vtable[9]`/`vtable[8]` dual dispatch.** The documented
  synchronous and asynchronous tables contain 24 and 50 cases, respectively. They resolve
  the actor via `FUN_004d9910` and call `actor->vftable[9]` for the
  synchronous tier. The actor type stored in the zone's actor map is
  `Application::Main::RaptureElement` (BCS-Y-0539, vftable 0x00F91014 +
  secondary 0x00F91138) - not `Application::Scene::Actor::*` or a Lua
  control class. There are 23 `Element` classes (1 base `RaptureElement` + 22
  derived: DaemonElement, RelativeElement, XamlElement, FormElement,
  ClientWorkElement, CustomControlElement, BootupElement, CameraElement,
  CommonResourceElement, GameManagerElement, ScreenshotManagerElement,
  CutManagerElement, MainElement, TargetElement, CharaElement,
  MapLayoutElement, SqwtElement, WidgetElement, EffectElement,
  EffectDebugElement, LightElement, DebugInfoElement). Two classes have
  large per-class sync handlers: `CharaElement::vftable[9]` = `FUN_0058CCA0`
  (BCS-Y-0540, 2563 bytes, 41 opcodes) and
  `MapLayoutElement::vftable[9]` = `FUN_0059CED0` (BCS-Y-0541, 272 bytes, 5
  opcodes). The other 20 derived classes share
  `FUN_004d8860` (BCS-Y-0280, 864 bytes, 24 cases).

  A parallel **async tier** runs on `vtable[8]` (not 9), fed by a lock-free
  `Sqex::Thread::Queue<MainPacket>` (BCS-S-0048) hosted in
  `Application::Main::MainModule` at `+0x17928` (MainPacket is the 0x60-byte
  entry, BCS-S-0049). Game logic - not s2c
  traffic - is the producer: `FUN_007CE7B0` (65+ call sites) builds a
  MainPacket with `event_type = opcode + 3` and enqueues it. The next frame
  `FUN_004DAA10` (BCS-Y-0537) drains the queue, subtracts 3, and calls
  `actor->vtable[8](opcode, payload, length)`. Of the 23 Element classes'
  secondary-vtable slot 8, 10 have per-class opcode-switch dispatchers (for
  example `CharaElement`'s async dispatcher `FUN_0058E0C0`, 17 cases,
  0x4A..0x64) and 13 default to a 3-byte no-op
  (`FUN_00A72A20`). The async tier is the engine's per-frame internal event
  bus, not a second packet-handling tier.
- **Pattern C - dedicated case handlers.** 14 low-switch cases run bespoke
  logic: `0x02` peer init, `0x03` string command, `0x04` complex re-init,
  `0x06` simple call, `0x07` tick-style walk (also emits c2s `0x00CA` as
  periodic sync via `FUN_004E0240`), `0x08..0x0B` position/vector arrays,
  `0x0C` scalar pair, `0x0E`/`0x11` shutdown, `0x00CA` AddActor,
  `0x00CB` RemoveActor (`vftable[0](1)` destroy), `0x05`/`0x0D`/`0x10`
  fallthrough to `vftable[9]` on a session-level object at
  `param_1 + 0x4e0`.
- **Pattern D - sub-dispatchers.** `FUN_004D8860` (BCS-Y-0280) and siblings
  reachable from `FUN_004DC690`'s case bodies route a further layer of
  opcodes.
- **Pattern E - unrouted observed opcodes.** Some pcap-observed s2c opcodes
  have no case in any documented dispatcher: `0x0147` InventorySetEndPacket,
  `0x00D2` (33 pcap hits). Their routes are unresolved in this model.

Refs: `manifests/receiver_discovery.json`, `manifests/actor_cluster_dispatch_model.json`,
and `manifests/operation_opcode_map_outbound.json`. BCS-Y-0279, BCS-Y-0280, BCS-Y-0314,
BCS-Y-0321, BCS-Y-0525..BCS-Y-0527, BCS-Y-0535..BCS-Y-0541,
BCS-Y-0612..BCS-Y-0613, BCS-Y-0838; BCS-Y-0791 (Element class enumeration, 23 total;
multiple-inheritance secondary vtables are not distinct classes).

### Lobby s2c 0x000D projects record windows into slot entries

BCS-Y-0017 (`FUN_00DAA9F0`) routes lobby s2c `0x000D` directly to
`FUN_00DA76B0` with `packet+0x10`. The parser reads a byte count at body
`+0x09`, walks windows at stride `0x1D0`, and uses the low six bits of each
window's byte `+0x18` as a slot key. A new key copies `0x1D0` bytes from
window `+0x10` into a `0x2E0` slot entry, zeroes the next `0x100` bytes, and
copy-constructs the final `0x10`-byte embedded vector. A repeated key appends
the NUL-terminated string beginning at window `+0x50` to the first NUL at
slot `+0x40`. Neither C-string scan nor the append has a local bound.

The restricted retail capture now supplies one sanitized `0x000D`
observation in one of two deterministically labeled retained lobby sessions.
The other session has no `0x000D`, so cross-session byte invariance is not
claimable. Its observed body has two-entry capacity, a client-read count of
one, and a zero unused entry; its active append string terminates inside the
copied source.
Offsets not consumed by the bounded client route remain opaque.

Refs: `manifests/lobby_character_list_projection.json`,
`manifests/lobby_character_list_capture_correlation.json`; BCS-Y-0017,
BCS-Y-0019, BCS-Y-0023, BCS-Y-0076..BCS-Y-0080; BCS-S-0008, BCS-S-0009.

### Two independent s2c dispatch paths converge on the LuaActorImpl vtable

The client runs a second, independent inbound path parallel to the sync
zone-tick path above. On the network thread, per-channel `PacketBufferBase`
accumulators (one per Lobby/Zone/Chat) frame bytes into 0x238-byte packet
objects and drain them via `FUN_00DB6140` (BCS-Y-1035), dispatching each
through `FUN_00DB5300` (BCS-Y-1034) - a `std::map<uint, Handler*>` keyed on
the segment-header `target` field, using MSVC red-black-tree helpers
`FUN_004E4B40`/`FUN_004E4BA0`. This registry is structurally orthogonal to
`FUN_004DC690`'s switch tables and runs on a different thread. This evidence
does not establish whether the two opcode sets overlap.

Both paths reach the actor implementation interface at `actor+0x88`. During
event-condition setup this is `NullActorImpl::vftable` (BCS-Y-0162), not
`LuaActorImpl::vftable` (BCS-Y-0092). NullActorImpl slots 51 and 52 contain
the SetNotice and SetEmote receiver factories (BCS-Y-1106 and BCS-Y-1107);
the corresponding LuaActorImpl slots are no-op stubs. The shared ordinal
layout also includes LuaActorImpl slot 21 `onTouch` (BCS-Y-0203), slot 25
`onTargetChanged` (BCS-Y-0156), and slot 59 `onReceiveDataPacket`
(BCS-Y-0152).

Refs: BCS-Y-1034, BCS-Y-1035, BCS-Y-1036 (catalogued redundant with
BCS-Y-0092), BCS-Y-0092, BCS-Y-0152, BCS-Y-0156, BCS-Y-0203, BCS-Y-0279,
BCS-Y-0314, BCS-Y-0535, BCS-Y-0536, BCS-Y-0595, BCS-Y-0280.

### The C++/Lua bridge dispatch chain is a single 6-layer pipeline

For Pattern B opcodes whose handler terminates inside a `*Receiver` Lua-side
class (for example s2c `0x016B` `SetNoticeEventConditionReceiver`, `0x016C`
`SetEmoteEventConditionReceiver`), dispatch from wire arrival to the
Receiver's `Receive` method crosses the C++/Lua boundary through 6 stacked
layers, all on one continuous chain (not two parallel paths):

| Layer | Function | BCS-Y | Role |
|---:|---|---|---|
| 1 | `FUN_004DC690` case `0x16B`/`0x16C` | BCS-Y-0279, BCS-Y-0527 | wire arrival, falls to `actor->vftable[9]` |
| 2 | `CharaElement::vftable[9]` = `FUN_0058CCA0` | BCS-Y-0540 | per-Element sync handler; opcode not in its table, falls to default |
| 3 | `FUN_004D8860` sub-dispatcher | BCS-Y-0280 | 24-case default-branch router |
| 4 | `FUN_00574FE0`/`FUN_00574FF0` bridge trampoline | BCS-Y-0601, BCS-Y-0602 | reads the actor implementation interface at `actor+0x88`, indexes vtable slot 51/52 |
| 5 | `NullActorImpl::vftable[51]`/`[52]` | BCS-Y-0162, BCS-Y-1106, BCS-Y-1107 | constructs and registers the SetNotice or SetEmote receiver |
| 6 | `SetNoticeEventConditionReceiver::slot1` / `SetEmoteEventConditionReceiver::slot1` | BCS-Y-0734, BCS-Y-0736 | `RTDynamicCast` (ActorBase -> DirectorBase), routes to registration helpers |

`BCS-Y-0734` and `BCS-Y-0736` have zero direct callers anywhere in the
binary - they are exclusively virtual dispatch targets. This generalizes: a
static call-graph search from any `*Receiver::slot1` method returns empty,
because the receiver-class registry is wired into the runtime via C++
multiple-inheritance vtable slots, not direct calls. Finding the caller
means finding which trampoline reads the actor implementation vtable slot.

Refs: `manifests/pcap_opcode_coverage_matrix.json`. BCS-Y-0092, BCS-Y-0162,
BCS-Y-0279, BCS-Y-0280, BCS-Y-0527, BCS-Y-0540, BCS-Y-0601, BCS-Y-0602,
BCS-Y-0734, BCS-Y-0736, BCS-Y-1106, BCS-Y-1107.

### S2C 0x00DA stages a CharaElement-local battle effect

`FUN_004DC690` resolves the target Element and passes the packet pointer to
slot 9. For a normal-state `CharaElement`, `FUN_0058CCA0` (BCS-Y-0540) case
`0x00DA` reaches `FUN_0058CAD0` -> `FUN_0058C690`, which builds a battle-effect
record through the selector/stager pair and submits it through `FUN_005901D0`
(BCS-Y-0412). Restricted CharaElements reject this opcode at the entry guard;
other Element dynamic types have no `0x00DA` case and return without applying
it.

The submitted record enters the circular queue at actor `+0xA84` (array),
`+0xA88` (capacity), `+0xA8C` (head), and `+0xA90` (count). The per-actor tick
`FUN_0058DF90` drains one record through `FUN_0058DA10` (BCS-Y-1025). Types
`3..0xB` reach the visual-class dispatcher `FUN_0058CA80` (BCS-Y-1864) and
record adapter `FUN_0058A010` (BCS-Y-1865). This queue is neither the Element
slot-8 `MainPacket` bus nor a proven `CharaActionController` queue. The closest
battle-result VFX path stops at an indirect object/vtable dispatch, so no
static edge currently joins these systems.

Refs: BCS-Y-0412, BCS-Y-0540, BCS-Y-1025, BCS-Y-1864..1868.

### RaptureElementContainer embeds an anonymous element registry at +0x4AC

`FUN_004DBF40` (BCS-Y-1998) constructs an exact `0x48`-byte member at
`RaptureElementContainer+0x4AC`; the next direct container field begins at
`+0x4F4`. `FUN_0053B230` (BCS-Y-2171) sizes a 28-entry callback vector
at member `+0x04..+0x0C`, zeroes eight of ten fixed cache dwords through
`+0x34`, constructs a map-like cache at `+0x38..+0x43`, and zeroes the final
fixed cache at `+0x44`. The invoker later owns writes to all ten cache dwords,
including constructor-untouched `+0x24` and `+0x30`.
`FUN_004DED90` (BCS-Y-2172) destroys the map-like member and callback
allocation. Neither constructor installs a vftable, so no directly evidenced
RTTI record or retail class name identifies the whole member. The catalog
therefore uses the descriptive `ApplicationMainRaptureElementRegistry` name
for a structurally bounded anonymous registry/cache member, not a recovered
source type or template spelling.

The builder installs 25 uniform heap factories and leaves selectors `0x17`,
`0x18`, and `0x1B` null. Each factory returns zero on allocation failure and
otherwise returns its constructor result; the recovered C++ return signatures
remain unknown. Constructor vftables and RTTI establish these class identities:

| Selector | Class | Bytes | Invoker cache |
|---|---|---:|---|
| `0x00` | `DaemonElement` | `0x94` | none directly evidenced |
| `0x01` | `CommonResourceElement` | `0x98` | none directly evidenced |
| `0x02` | `CameraElement` | `0x194` | member `+0x18` / container `+0x4C4` |
| `0x03` | `CutManagerElement` | `0x120` | member `+0x1C` / container `+0x4C8` |
| `0x04` | `GameManagerElement` | `0x260` | member `+0x20` / container `+0x4CC` |
| `0x05` | `BootupElement` | `0x130` | member `+0x24` / container `+0x4D0` |
| `0x06` | `MainElement` | `0xCC` | member `+0x10` / container `+0x4BC` |
| `0x07` | `TargetElement` | `0x104` | member `+0x14` / container `+0x4C0` |
| `0x08` | `CharaElement` | `0xEF0` | member `+0x38` map, keyed by encoded id |
| `0x09` | `MapLayoutElement` | `0x208` | member `+0x34` / container `+0x4E0` |
| `0x0A` | `EffectElement` | `0x9C` | none directly evidenced |
| `0x0B` | `CustomControlElement` | `0x98` | none directly evidenced |
| `0x0C` | `ScreenshotManagerElement` | `0x1B8` | member `+0x28` / container `+0x4D4` |
| `0x0D` | `ClientWorkElement` | `0x838` | member `+0x2C` / container `+0x4D8` |
| `0x0E` | `WidgetElement` | `0xFB0` | member `+0x30` / container `+0x4DC` |
| `0x0F` | `SqwtElement` | `0x98` | none directly evidenced |
| `0x10` | `DebugWindow` | `0x1E78` | none directly evidenced |
| `0x11` | `LuaDebugLog` | `0xF0` | member `+0x44` / container `+0x4F0` |
| `0x12` | `LuaDebugSelect` | `0x100` | none directly evidenced |
| `0x13` | `LuaDebugOut` | `0xBC8` | none directly evidenced |
| `0x14` | `LightElement` | `0x94` | none directly evidenced |
| `0x15` | `DebugInfoElement` | `0x94` | none directly evidenced |
| `0x16` | `EffectDebugElement` | `0x120` | none directly evidenced |
| `0x19` | `XamlElement` | `0xB8` | none directly evidenced |
| `0x1A` | `FormElement` | `0x280` | none directly evidenced |

`FUN_00537620` (BCS-Y-0530) is the sole indexed invoker. Its two direct
callers always form `ECX = container+0x4AC`. `FUN_004D90C0` accepts a selector
and encoded object id; `FUN_004D7C10` accepts a selector but separately forms
the encoded id as `0xC1000000 + allocator_index`, or `0xC0000000` on the
allocator sentinel. The fixed initialization batch in `FUN_004D9110` supplies
11 selector/id pairs. Other direct routes provide literal selectors `0x05`,
`0x08`, `0x0A`, `0x0B`, `0x0F`, and `0x1A`, plus dynamic selectors from a
packet field or virtual slot `+0x50`. The complete recorded virtual domain is
bounded: `Control::SpreadSheet` slot `+0x50` returns selector `0`, while the
shared `Control::WidgetBase` and `DesktopUtil` entry returns `0x1A`. Their
slot-`+0x6C` wrappers are the only direct callers of `FUN_0075BE10`, which
passes those selectors to the auto-id wrapper. Computed, indirect, and
unanalyzed vtables remain outside that census.

The configured instruction listing closes the other selector-`0x1A` producer.
Inside `FUN_00774AD0` (BCS-Y-1019/BCS-Y-1353), callsite `0x00774B78` pushes
encoded id `0xC0000024` and selector `0x1A`, reaching the `0x280`-byte
`FormElement` factory BCS-Y-2195. The branch is gated by equality between the
record's actor id and the local-player actor id from `FUN_004D7490`; it first looks up the fixed id,
creates only when absent, then obtains the Lua class table named
`DesktopWidget` and calls `FUN_004D87C0`. Its full inbound route is
`FUN_004DC690 -> FUN_0058CCA0 -> FUN_004D8860 -> FUN_00574780 ->
FUN_00774AD0`. The actor and implementation object are already present; this
path follows a failed `LuaActorImpl` cast and a `NullActorImpl` probe. It is
therefore local-player actor-record apply plus a DesktopWidget/FormElement
setup handoff, not creation of the actor target or MyPlayer control. Direct
ordering does not make it the separate `+0x16C` zone-bind state machine.
`FUN_0075BE50` (BCS-Y-2200) implements the same fixed-id ensure operation but
has no recorded direct reference, so no reachable lifecycle is assigned to it.

`FUN_00585800` is a separate battle-result visual classifier. Depending on
its caller fallback and classifier results it returns `0x05..0x11`. Seven
recorded callers feed battle-result staging; `FUN_0058AB60` instead passes the
result to `FUN_00589F60` and returns its predicate. None is either registry
wrapper or the indexed invoker. Numeric overlap therefore does not establish
a registry route. Its bucket-1 split uses effect upper ids `0x0D..0x13` and
`0x0FE9` to choose visual result `0x0D`; those values are effect-id fragments,
not registry selectors or encoded RaptureElement ids. The verified
direct-reference census remains bounded:
computed, indirect, dynamic, and unanalyzed propagation can be absent.

Selector `0x0D` retains the earlier `ClientWorkElement` closure. S2C `0x018D`
and `FUN_00691F30` consume its embedded storage at object `+0x98`, and complete
teardown is BCS-Y-2170. `FUN_005374D0` (BCS-Y-2173) clears fixed caches for its
directly compared ids and otherwise erases from the selector-`0x08` map. Its
ScreenshotManager comparison is literal `0x0000000C`, not initialization id
`0xC000000C`; the catalog preserves that mismatch without correction.
Selector `0x1A` has no direct invoker cache. Its fixed-id lookup uses the
container actor/object map, while ordinary RaptureElement registration,
removal, and destruction govern the FormElement outside the registry's fixed
cache fields. The constant `0xC0000024` alone is not packet, spawn, player, or
zone-transition identity evidence.

Refs: `manifests/rapture_selector_0d_clientwork.json`; BCS-S-0053,
BCS-S-0491; BCS-Y-0530, BCS-Y-1330..1334, BCS-Y-1998, BCS-Y-2033..2055,
BCS-Y-2169..2200.

### S2C 0x018D projects ClientWork rows into XML-backed MapScreen data

The canonical opcode identity remains neutral `_0x018D`; the historical
`PartyMapMarkerUpdatePacket` label is not an evidence-backed retail packet
name. The immutable wire application is 0x298 bytes, with sixteen physical
0x28-byte rows at +0x10 and a count byte at +0x290. `FUN_0055CF70`
(BCS-Y-0890) projects that separate wire layout into `ClientWorkStorage`:
records begin at storage +0x18 with 0x78 stride, and the count is widened into
storage +0x14 without a clamp to the physical capacity.

The first proven presentation route is:

`RaptureElementContainer+0x4D8 -> ClientWorkElement+0x98 -> ClientWorkStorage`
`-> RaptureElementContainer+0x17858 -> MapScreenControl -> FUN_00671400`.

`MapScreenControl` is a retail RTTI class with exact complete-object size
0xA70 (BCS-S-0492). Its constructor BCS-Y-2203 installs vftables at +0x000,
+0x0B4, +0x194, and +0x2A4. It retains the container pointer at +0x5F0;
primary vtable slot 10 (BCS-Y-2204) registers the complete pointer at owner
+0x17858, and BCS-Y-2205 clears that slot during teardown. The registry field
is a non-owning registration. The two factories own allocation, and primary
slot 0 (BCS-Y-2206) is the deleting destructor.

The presenter requires byte `MapScreenControl+0x57C == 2`. It lazily resolves
exact resource key `group_marker_data`, dynamically casts the resource from
`Sqwt::ResourceDictionary` to `Sqwt::Data::SqwtXmlDataMaker`, and caches the
borrowed pointer at +0x9E8. MapScreenControl teardown has no release edge for
that cached pointer. Primary vtable slot 7 (BCS-Y-2222, descriptive name)
follows the local resource collection pointer at +0x294, scans the pointer
range held at collection +0x08/+0x0C, compares the requested key with each
ResourceDictionary-derived object's owned +0x4C key string, and delegates a
miss through the parent resource chain. The returned complete object is the
value; the presenter only borrows it.

`Sqwt::ResourceDictionary` is a retail RTTI class with exact size 0xC4
(BCS-S-0496). BCS-Y-2223/2224 construct and tear down the class,
BCS-Y-2225 allocates it, and BCS-Y-2226 is deleting destruction. Its teardown
destroys the +0x4C key wrapper. The 0x210-byte data maker (BCS-S-0494) derives
from that class, owns embedded property state, and owns a 0xE4-byte
`Sqwt::Xml::XmlDocument` at +0x11C (BCS-S-0493). Accepted source rows are
compacted to dense zero-based indices; the source record keys are not retained
as XML row keys.

The generic markup producer is also concrete. BCS-Y-2227 recognizes the
`SqwtXmlDataMaker` tag and installs the RTTI-confirmed nine-slot
`Sqwt::Markup::XamlSqwtXmlDataMaker` vtable. Slot 8, BCS-Y-2228, allocates
0x210 bytes and calls the concrete data-maker constructor; BCS-Y-2229 is a
second allocating factory. This proves how a data maker can be materialized,
not which factory or package supplied the instance keyed `group_marker_data`.

The package references remain separate. `common/mapMarker.le.spk` is used by
two MapScreen callbacks that apply the package with instances `m00010` and
`m00020` to RTTI-cast `Sqwt::Controls::SparkleControl` objects.
`debug/pc_mark_sample.le.spk` is assigned only by MapScreenControl property
handler case 0x1F to +0xA00. Neither route inserts `group_marker_data`, passes
that key, or establishes package ownership. Shared control co-residence and
MapMarker-like names are not registration edges.

Each accepted row receives the exact UI property groups `X:Int`, `Z:Int`,
`Layout:Int`, `Text:String`, `Visibility:String=Visible`,
`SparkleSequence:String=m00002`, and
`Template:String=MapMarkerParty`, followed by at most one `Update`. These are
presentation property strings after local transforms, not proof that the
wire fields are world coordinates, actor ids, icons, labels, or server data.
BCS-Y-2211 removes stale suffix indices in descending order with exact
`RemoveIndex` state.

`MapMarkerParty` has no match in the complete 5,623-row retail RTTI export.
The presenter supplies it as the String value of the Template property; it
does not call a native constructor or expose a native marker vtable. The
bounded lifetime is therefore the XmlDocument-backed presentation row, not a
separately cataloged marker object. The XamlSqwtXmlDataMaker path materializes
the data maker, not the object named by the Template value. A framework object
may be materialized from `MapMarkerParty` at runtime, but its type and
ownership remain outside the static route.

The row helper uses a separate stack-only 0x18-byte context (BCS-S-0495).
BCS-Y-2212 copies it, BCS-Y-2214 uses it as hidden `this` while deriving
record +0x20 and +0x74, and BCS-Y-2213 tears it down after apply. Its catalog
name is descriptive because no retail RTTI or source name is established.

`PcSearchWidgetOperator` remains separate. Its retail vtable 0x00FC8424 slot
29 is BCS-Y-2221. That method reaches the same ClientWork storage, requires
+0x798 nonzero and count +0x14 equal to one, calls `FUN_00691E80` without a
storage or record pointer, and clears +0x798. This proves a later gate, not
PcSearch ownership of MapScreenControl, group-marker rows, or marker
presentation.

Refs: `manifests/s2c_018d_map_marker_presentation.json`; BCS-S-0078..0080,
BCS-S-0492..0496; BCS-Y-0890, BCS-Y-2201..2229.

### The per-actor rebuild transaction: s2c 0x00CA opens, only 0x00CC closes it

Addresses are VAs in retail `ffxivgame.exe`, 15,996,808 bytes, SHA-256
`9341f2b4567440b310a4d494f5cc5599ca334ba51c8042247317ff466492f2e9`, image base
`0x00400000`. The rows below are static. They were read from instructions and
table cells with ghidra-cli on Ghidra 12.1.4, LLVM objdump, and file-backed PE
reads. "+4" is the u32 at application offset `0x04`.

#### Open

Case `0xCA` of `FUN_004DC690` starts at `0x004DCCBF` (BCS-Y-0525). It looks up
the element with `0x004D9910`. The factory `0x004D90C0` runs only when the
lookup returns null (`0x004DCCCC`). Both arms store 1 in element byte `+0x92`
(`0x004DCCDD`), a byte the constructor `0x004DAB50` zeroes (BCS-Y-0539). Both
then call `0x004CAF60` (`0x004DCCEC`, BCS-Y-1835) and leave the case. The case
reuses a held element. It does not destroy or replace it. `0x004CAF60` acts
only for the self ID and calls `0x004CA100`, which can send c2s `0x01CB`
(BCS-Y-1071).

#### Gate predicate

`0x004D8830` (BCS-Y-1836) returns 0, a closed gate, only when all of these
hold. In every other state it returns 1.

1. Element byte `+0x92` is nonzero.
2. The holder pointer, the dword at element `+0x80`, is nonzero.
3. `0x00574AA0` (BCS-Y-0612) returns true. It loads the implementation pointer
   from the holder and returns false when that is null. Otherwise it tail-jumps
   to implementation vtable slot 2.

| Installed table | Slot 2 cell | Target and result |
| --- | --- | --- |
| LuaActorImpl `0x00FDFB2C` | `0x00FDFB34` | `0x007595F0` returns 1 |
| NullActorImpl `0x00FE02AC` | `0x00FE02B4` | `0x0075AB60` returns whether byte `+0x50` is nonzero |

`+0x92` alone therefore does not close the gate.

The NullActorImpl byte has a traced setter. The request constructor
`0x005745F0` casts the holder's implementation to NullActorImpl at `0x00574649`
(type descriptor `0x01270AD4`) and calls `0x0075AB70` at `0x00574658`.
`0x0075AB74` stores 1 in byte `+0x50`. The
[appearance admission trace](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/resource/attribute-resource-and-scene-binding.md#appearance-admission-before-binding)
records this route. The NullActorImpl constructor zeroes the byte at
`0x0076A05D`. `0x0075AB80` also zeroes it, and `0x00574680` calls it at
`0x005746D4` when request byte `+0x0C` is nonzero.

A scan of `.text` for relative calls finds `0x00574658` as the one site for
`0x0075AB70`. It finds three sites for `0x005745F0`: `0x00774833` and
`0x00774A39` in `0x00774700`, and `0x00775032` in the record apply
`0x00774AD0`. The scan does not cover indirect calls. Which of these routes run
at a first spawn or a seam, and when the byte is cleared again, is not traced.

INFERRED: at a first spawn, an element takes every opcode between `0x00CA` and
`0x00CC` while it holds its constructed NullActorImpl with `+0x50` zero. The
link is that no request leaves the byte set before the `0x00CC`.

#### What a closed gate admits on a CharaElement

The [element-routed opcode set](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/net/receive-dispatch-ranges.md#element-routed-opcodes)
reaches `CharaElement` slot 9, `0x0058CCA0` (BCS-Y-0540). A nonzero predicate
result jumps to the case selection at `0x0058CD21`. A zero result first runs a
filter. It compares the opcode with `0x0134` and reads byte and target tables
`0x0058D6B0` / `0x0058D6A4` below it and `0x0058D8C4` / `0x0058D8BC` above it.
A rejected opcode jumps to the exit `0x0058D67D`.

The filter is not the whole result. Every admitted opcode then takes the case
selection. It uses tables `0x0058D7E4` / `0x0058D788` below `0x0134` and
`0x0058D994` / `0x0058D930` above it.

| Opcode past the filter | Case target | Closed-gate result |
| --- | --- | --- |
| `0x000F` | `0x0058CD71` | Reaches its case |
| `0x00CC` | `0x0058D675`, which calls `0x004D8860` | Takes the closed arm below |
| `0x00CE`, only with +4 equal to `0xFFFFFFFF` | `0x0058CE03` | Reaches its case |
| `0x00E2` | `0x0058CD81` | Reaches its case |
| `0x00E3` | `0x0058CDF3` | Reaches its case |
| `0x0134` | `0x0058D319` | Reaches its case |
| `0x0137` | `0x0058D675`, which calls `0x004D8860` | Dropped |
| `0x0144` | `0x0058D44B` | Reaches its case |
| `0x0145` | `0x0058D4C0` | Reaches its case |
| `0x0197` | `0x0058D34C` | Reaches its case |
| `0x01A0` | `0x0058D3BE` | Reaches its case |

For `0x00CE` the filter arm at `0x0058CD17` compares the dword at message
`+0x14` with -1 and exits on any other value. For `0x0137` the filter admits
the opcode through `0x0058D8C4`. In the case selection, byte `0x0058D996`
holds index 24 and cell `0x0058D990` of table `0x0058D930` holds
`0x0058D675`. `0x004D8860` (BCS-Y-0280) repeats the three gate conditions, and
its closed arm accepts `0x00CC` alone. `0x0137` therefore does not reach its
SyncMemory case while the gate is closed.

The effective closed set is `0x000F`, `0x00CC`, `0x00E2`, `0x00E3`, `0x0134`,
`0x0144`, `0x0145`, `0x0197`, `0x01A0`, and `0x00CE` with +4 equal to
`0xFFFFFFFF`. Every other element-routed opcode is dropped on a closed
CharaElement. Examples are `0x00CD`, `0x00CF`, `0x00D0`, `0x00D6`, `0x0137`,
`0x013D`, `0x0179`, and `0x017B`. "Reaches its case" does not establish that
the case has an effect. Each case keeps its own conditions.

#### Close

In the closed arm, `0x004D8860` calls `0x00575860` (BCS-Y-0613) and then
zeroes `+0x92` (`0x004D88B0`). The receiver of that call is not the element's
implementation. It is `+0x510` of the object at element `+0x7C`. The arguments
are a copy of the element key and message `+0x10`. `0x00758E80` stores the
first payload dword at `+0x14` of the object held at receiver `+0x04`.
`0x00764630` (BCS-Y-1020) then runs on that object's `+0x18`. It clears its own
receiver's byte `+0xBC` only when its dword `+0x08` is 1, that byte is nonzero,
and the dword that `0x00CC73B0` copies for the first listed entry equals the
key. INFERRED: this receiver is the list in
[current area master and the area list](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/actor/current-area-master-list.md),
where `+0x08` is the entry count and a nonzero `+0xBC` makes the next insertion
evict the first entry. The unproved link is the identity of the object that
holds the list. This arm does not call the record apply route.

In the open case, `0x004D8860` zeroes `+0x92` (`0x004D88EA`) and calls
`0x00574780` (BCS-Y-0588) when the holder is nonzero. That routine reaches the
record apply `0x00774AD0` (BCS-Y-1019) only when the implementation is not
already a LuaActorImpl. These two stores are the inspected clears of `+0x92`.

The two cited retail captures pair the bracket: s2c `0x00CA` and s2c
`0x00CC` occur in a 1:1 ratio in `xivl-captures:sources/pcap-1.23b/objects/moving_around_gridania.pcapng`
(281:281) and `from_gridania_to_blackshroud.pcapng` (27:27).
`xivl-captures:studies/seam-self-position-block/README.md` records the self
blocks at map changes and the client records that follow them.

#### Limits

At a seam, a repeated self `0x00CA` closes this gate only if slot 2 of the
implementation that the self holder then contains returns true. A retained
LuaActorImpl is one sufficient way. A NullActorImpl with byte `+0x50` nonzero
also meets the condition. That join is not proved. Routes that can replace the
implementation or write the byte exist. Their timing at a map change is not
traced.

Refs: [xivl-captures:derived/payload_layouts.json](https://github.com/XIVLegacy/xivl-captures/blob/main/derived/payload_layouts.json); `xivl-captures:sources/pcap-1.23b/objects/moving_around_gridania.pcapng`,
`from_gridania_to_blackshroud.pcapng` (via [xivl-captures:tools/extractors/extract_streams.py](https://github.com/XIVLegacy/xivl-captures/blob/main/tools/extractors/extract_streams.py)).
BCS-Y-0279, BCS-Y-0280, BCS-Y-0525, BCS-Y-0539, BCS-Y-0540, BCS-Y-0588,
BCS-Y-0612, BCS-Y-0613, BCS-Y-1019, BCS-Y-1020, BCS-Y-1071,
BCS-Y-1834..BCS-Y-1837.

## Command intent and state model

### 1.x combat is asymmetric between s2c display and c2s intent

The s2c display side uses dedicated `CommandResult*` opcodes (`0x0139..0x013C`,
four shape variants for 0/1/10/18 targets). The evidenced c2s command-event
path rides the generic `EventStartPacket` `0x012D` frame. Combat captures use
that envelope, but so do many noncombat scenarios; no separate per-skill
opcode or stable scalar `gameCommand` row id is proven. The direct PlayerBase
trace closes the two formerly generic dwords. Application `+0x08` comes from
the command ActorBase object's resolved Lua control binding entry at `+0x70`:
`FUN_0070A010` extracts the command object, `FUN_00CC73B0` resolves it through
`FUN_00CD7A30`/`FUN_00CC7030`, `FUN_00895860` stores the result at
`Event::Base+0x08`, and the EventStart wrapper forwards it. This is a runtime
Lua control/class SID-domain binding token. The writer stores it before
conditional registry validation; its six callers constrain it to allocated,
copied, default, or caller-supplied values. It is not a stable enum, flags
field, command-class discriminator, sheet row, or runtime argument.
Application `+0x0C` is CRC32 of
the exact 128-byte Lua parameter tail, computed by `FUN_00D3AB60` through
`FUN_00D3A380`. The command-specific meaning remains in the owner, binding
value, inline name/data, and serialized Lua tail. The
`CharaActionController` RTTI (BCS-Y-0055) is a receive-side
playback/queue class, not a c2s emitter. The `0x012D` builder is
`FUN_00776760` (BCS-Y-0426); its payload layout is BCS-S-0034
`MapEventStartPayload`. Send chain: `FUN_0075E230`/`FUN_0075E1C0`+`FUN_0089E0D0`
-> `FUN_00776760` -> `FUN_004D6D30` (zone gate) -> `FUN_004E0240` (forwarder)
-> `FUN_00DAE010` (terminal). The preserved script gates command execution on
a 50-byte combined string limit, a burst blocker, `_canExecuteCommand`, and the
dynamic `command.canFire` call. Range, resource, recast, and mode checks remain
command-specific behind that indirect boundary and are not server behavior.

Refs: `manifests/combat_command_emission.json`,
`manifests/combat_action_c2s_findings.json`.
BCS-Y-0426..BCS-Y-0434; BCS-S-0034.

### Surveyed Lua N-API setters remain client-local

Surveyed Lua N-API setters stay local to the client and never emit c2s packets:

| Setter | Local write target | Server-visible mirror | BCS-Y |
|---|---|---|---|
| `_setActorExtraStat` | `CharaSubStatStorage+0x10` low byte via `FUN_006FA980` (BCS-Y-1611); fires `_onChangeNetStatUser`/`_onChangeNetStatSystem` | s2c `0x0145` ChangeActorExtraStat (inbound) | BCS-Y-0442 |
| `_setVisible` | scene packet ids `0x10`/`0x11` (local scene state) | none observed | n/a |
| `_setGroundOn` | record `0x12` -> scene packet `0x27` | none observed | n/a |
| `_setSubStatStatus` | empty Lua stub; no native N-API registration | n/a | n/a |

No path from these setters reaches the EventStart `0x012D` builder or any
other c2s emitter. The observed state synchronization is inbound through s2c
`0x0144` ChangeActorSubStatModeBorder, `0x0145` ChangeActorExtraStat, and
`0x0179` ChangeActorSubStatStatus. The c2s evidence here covers command intent,
not server retransmission behavior.
`_setSubStatStatus` demonstrates that not every advertised Lua name has a
native binding wired up.

Refs: `manifests/lua_napi_c2s_trace_findings.json`,
`manifests/lua_napi_c2s_survey_findings.json`. BCS-Y-1611, BCS-Y-0442.

### s2c state-push receivers do not gate on Group::SharedWork registration

The `Group::SharedWork` member lookup is a single funnel:
`FUN_006C97A0` (BCS-Y-1792) is the only lookup-or-create accessor, calling
`FUN_006C8AC0` (BCS-Y-1793, find) and `FUN_006C8C20` (BCS-Y-1794,
create-if-absent). All 6 callers of `FUN_006C97A0` are in the SharedWork
`vftable` slot-22 property-copy family (`FUN_006C9930` BCS-Y-1796 + 5
siblings) - covering all 38 receivers at once. No s2c state-push receiver
consults the SharedWork member lookup: general receivers (`UserDataReceiver::apply`
at `0x0133`, BCS-Y-1665; `SetTalkEventConditionReceiver::apply` at `0x012E`)
apply against their own payload and an RTTI-cast of the actor object handed
to them directly. SharedWork gating is confined to the Group property-sync
opcodes themselves: `0x017A` SynchGroupWorkValues (BCS-Y-1795/BCS-Y-0873),
`0x0187` SetOccupancyGroup (BCS-Y-0885), and `0x018B` SetGroupLayoutId.

Refs: `manifests/sharedwork_gate_audit.json`,
`manifests/receiver_opcode_map_inbound.json`. BCS-Y-0873, BCS-Y-0885,
BCS-Y-1665, BCS-Y-1792..BCS-Y-1796.

## Zone actor binding and Lua class readiness

A single causal chain runs from the Group spawn burst to loading-screen
dismissal. Each stage gates the next.

**Group spawn-burst completion (ring drain).** `Group::PacketProcessor::OnPacket`
(`FUN_006CDE30`, BCS-Y-0070, vtable slot 1) latches `+0xe8` (sub-decoder 1 at
`this+0x40`) and `+0xe9` (sub-decoder 2 at `this+0x94`) independently per
packet via buffer-equality compares (`FUN_00445D20`). The ring-buffer drain
(`FUN_006CDA80`) fires only when both are set. The 0x17C header handler
`FUN_00576250` (BCS-Y-0564) forwards into `FUN_006CC620` (BCS-Y-0874), which
on first hit performs one-time instance init (magic tag `0x2711` at
`packet+0x30`) and thereafter tail-calls the per-packet processor
`FUN_006cc070`. On a drain, `FUN_006CD8E0` (dispose-chain orchestrator) runs
an unconditional teardown that routes on the (old, new) state pair via
`FUN_006DB9A0`: ADD emits c2s `0x0133` GroupCreated (56 bytes,
`FUN_0075E950`, BCS-Y-0984, gated by `FUN_004D6D30` BCS-Y-0983) through
`FUN_006C8CF0` (84-byte actor alloc) and `FUN_006C72E0` (GroupStateAggregator,
BCS-Y-0985); two further conditional emits in the same teardown
(`FUN_006DAE90`, `FUN_006DACD0`) each fire c2s `0x0130` (32 bytes,
`FUN_0075E860`, sibling of BCS-Y-0329). For a spawn ADD transition, the
three emits produce exactly 2x c2s `0x0130` + 1x c2s `0x0133`. The
capture-derived manifest records (`manifests/pcap_opcode_evidence.json`:
c2s `0x0133` count=5, subpacket size 72 bytes = 56-byte body + 16-byte
header). This ACK triple is an emit-side effect of the client's own
ring-drain, not a sequencing token the server must wait on. If the
spawn-burst is structurally incomplete (a `0x17D` MembersBegin without a
matching `0x17E` MembersEnd, or a sequenceId mismatch), the ring never
drains and the actor never registers.

**Lua-bound readiness flag, `actor+0x5C`.** A one-byte flag on
`Application::Lua::Script::Client::Control::*` objects (actors and UI
widgets alike) meaning "this object's `LuaActorImpl` is installed / the
object is Lua-bound." Zero-initialized by the `ActorBase` ctor
`FUN_006DBB70` (BCS-Y-1710). Set to 1 by the per-frame actor-list installer
`FUN_00766F00` (BCS-Y-0135), gated on the owning actor-list reaching state
`+0x16C == 10` and on the validity predicate below. Consumers gate on it
directly: `KickClientOrderEventReceiver::Receive` (BCS-Y-0724)
short-circuits when `actor+0x5C == 0`; the preWarp engine gate `FUN_008A4410`
(BCS-Y-1789) fires `_onPreWarp` only if the widget's `+0x5C != 0`.

**Bind state machine, `+0x16C` on the container.** `FUN_007663D0`
(BCS-Y-1799) is a switch on the *container* object's `+0x16C` field (the
container is `InitializeWaitingActorContainer`, vftable `0x00FE0478`, ctor
`FUN_00773A30` BCS-Y-1802; the field is container-level, not
per-record): register `Debug` class (0->1), register
`WorldMaster` class (1->2), a native check (2->3), CommandDebugger
GM/DEV/TEST class loads (3/5->5/7/4), load the `/Area/` resource by name
compare via `FUN_00712BB0` (BCS-Y-1800) (7->8), match the pushed record's id
against the MyPlayer SID `0xC0000024` via `FUN_00CC9320` (BCS-Y-1801)
(8->9), match the container's paired handle at `+0x170` (9->10, terminal).

**The unifying validity gate, `+0x7d`.** `FUN_00CC72A0` (BCS-Y-1803, 19
callers) reads byte `+0x7d` off the object returned by the universal
handle-to-object resolver `FUN_00CD7A30` (BCS-Y-1581). This single predicate
gates both the `+0x16C` bind-state advance from 9 to 10 (a pre-switch
validation block, distinct from the case-9 handle compare) and the
`actor+0x5C = 1` install in `FUN_00766F00` - the two gates described above
are the same gate, not two independent ones. `+0x7d` lives on a lazy,
Lua class binding keyed by name with a flag cluster: `+0xc` = resolved
class object, `+0x7d` = VALID (class is defined), `+0x7e` = TENTATIVE
(named but undefined), `+0x7f` = active, `+0x80` = set on promotion. The
writer is `FUN_00CE1DD0` (BCS-Y-1805); the tentative-setter is `FUN_00CE2880`
(BCS-Y-1807, sets `+0x7e=1` when `FUN_00CD8870(name, create=0)` finds
nothing); the promoter is `FUN_00CD9360` (BCS-Y-1806), the Lua
class definition registrar, which uses names as keys - defining a class promotes
any pre-existing tentative entry of that name.

**The observed class definition path is driven by `require()`.**
The boot chunk redefines `require(name)` to call `_luaGameEngineRequire`
(`FUN_00D08A10`, BCS-Y-1809) -> file lookup `FUN_00D0CFB0` (BCS-Y-1811,
retries with `.lpb`) -> `_luaGameEngineLoad` (`FUN_00D08180`, BCS-Y-1810) ->
`luaL_loadbuffer` (`FUN_00CF4680`, BCS-Y-1812) -> run the chunk under a
guarded `pcall`. Running the chunk executes its top-level `_defineClass`,
reaching the promoter above. `FUN_00D08A10` has only a data cross-reference
(registered as a Lua C function by the boot registrar `FUN_00CD8990`,
BCS-Y-1813). Deferred ActorInstantiate initialization supplies a native
request through the engine's queued Lua `require` path, as
`xivl-decomp:docs/actor/zone-initialization-inputs.md`, "Deferred path to script
definition", records. A data-only xref to the Lua C function does not exclude
that native submission. An actor
created via `_createActor(className, ...)` (dispatched through vtable slot
`0x6c`) requires its class to already be defined - creation binds a name, it
does not load the class.

**Class hierarchy is a 2-layer build.** `FUN_0078eb70` (BCS-Y-1819)
registers exactly 57 native base-class path literals in the binary (for
example `/Area/Zone/ZoneBaseClass`, `/Chara/Npc/NpcBaseClass`,
`/Chara/Player/PlayerBaseClass`, `/World/WorldMaster`,
`/GameData/SpreadSheet`) via `FUN_00447260`; the full indexed list is
`manifests/client_class_registry.json`. Every concrete leaf class
(zone masters, populace variants, directors) is defined at runtime by Lua
`_defineClass(child, parent)` from the LPB script corpus (2435
`_defineClass` reference sites) - none of these leaf class names exist as
string literals in the binary. The bootstrap submits core player and world
paths for preload. Deferred ActorInstantiate also retains its received path
at descriptor `+0xAC` and submits it through
`FUN_00CC76F0 -> FUN_00CD7DA0 -> FUN_00D0C440`. The queued loader supplies
that path to `require`; class-dependent creation still needs the resulting
named class to be defined. A missing or failed script load is separate from
having received an actor record. The native submission does not establish
an actual request's successful definition, completion callback or first binding.

`FUN_0055d2b0` (BCS-Y-1820) observes numeric-column reads for
`actorclass_graphic`, but no tracked artifact identifies the id-to-classPath
or zone-id-to-internal-name string bindings.

Refs: `manifests/sharedwork_gate_audit.json`,
`manifests/actor_5c_readiness_gate.json`,
`manifests/actor_16c_bind_state_machine.json`,
`manifests/bind_state_stall_resolution.json`,
`manifests/director_tentative_class.json`,
`manifests/director_class_load_trigger.json`,
`manifests/seed_classpath_audit.json`,
`manifests/client_class_registry.json`. BCS-Y-0135, BCS-Y-0724, BCS-Y-0873,
BCS-Y-0983..BCS-Y-0985, BCS-Y-1019, BCS-Y-1020, BCS-Y-1056, BCS-Y-1557,
BCS-Y-1576, BCS-Y-1581, BCS-Y-1665, BCS-Y-1701, BCS-Y-1710, BCS-Y-1711,
BCS-Y-1789, BCS-Y-1792..BCS-Y-1813, BCS-Y-1819, BCS-Y-1820,
BCS-Y-1834..BCS-Y-1837.

## Resource file I/O

### LocalFile owns the CRT stream opened for a DAT request

One exact-build runtime observation reached `Sqex::File::LocalFile` open member
`FUN_00453C00` (BCS-Y-2233) for a read-mode DAT request on the Resource
FileThread. The member is x86 `__thiscall`-shaped: `ECX` is the LocalFile
object, three callee-clean arguments carry a caller path wrapper, narrow mode,
and retry count, and `RET 0x0C` removes them. It converts path and mode into
temporary UTF-16 strings and passes `this+0x04` as `FILE**` to `_wfopen_s` at
`0x00453CD5`. The observed call used mode `rb`, returned errno zero, stored a
non-null stream, and entered the member's success path.

At post-call address `0x00453CDA`, the three `_wfopen_s` arguments remain on
the stack. The enclosing member caller return is therefore at `[ESP+0xC4]`
and equals `0x00C96984`; the retry count is at `[ESP+0xD0]`. `[ESP+0xC0]` is
not that return. Static call and vtable evidence narrows the active chain to
BCS-Y-2234 at `0x00C96984`,
FileThread slot 2 BCS-Y-2235 at `0x00C96B6D`, generic thread run BCS-Y-2239
at `0x00D3566D`, and the CRT thread wrapper at `0x00DC41A9`.
`0x00C96B62` is an earlier return site inside the same slot-2 function, not an
additional caller frame.

A second exact-build observation changed one UTF-16 code unit in the temporary
wide path for one `rb` attempt from `data\2A\08\00\17.DAT` to the prechecked
missing path `data\2A\08\00\1G.DAT`. The Resource path wrapper and installed
files were not modified. At `0x00453CDA`, `_wfopen_s` returned errno 2, the
`FILE*` output remained null, and the original code unit and full path buffer
were restored before error handling. Retry count zero bypassed the retry loop,
`FUN_00456960` ran once with argument 2, and BCS-Y-2233 returned false in `AL`.
BCS-Y-2234 returned to FileThread slot 2 at `0x00C96B6D`, and the slot returned
at `0x00C96B73`.

No original-path retry occurred before that return, and no original-path open
or fallback path was observed during the following 15 seconds. This is a
bounded result for one request, not evidence that missing-file fallback is
globally absent.

The stream ownership is bounded. `SqexFileLocalFile+0x04` (BCS-S-0162) owns
the `FILE*`. BCS-Y-2236 flushes, closes, and clears it. LocalFile vtable slot
0 BCS-Y-2237 applies that teardown to scalar or 0x2010-stride vector records,
and FileThread teardown BCS-Y-2238 invokes it over the array owned at
FileThread `+0x8C`. This proves eventual terminal cleanup. It does not yet
identify the normal per-request close point for the observed read open.

The observed relative path spells the same hex groups as resource id
`0x2A080017`, but the request was not observed entering a numeric resource-id
formatter. That relationship remains inferred. The exact-build pre-open
signature at `0x00C96972` is unique in the pinned executable, but cross-build
stability is not established. Successful substituted-path ownership and read
completion, path-buffer ownership for an override, original-path identity
forwarding at the pre-open boundary, and the exact normal-read close point
remain unresolved. The evidence does not yet support an exact-build launcher
hook at this boundary.

Refs: `manifests/resource_dat_open.json`; BCS-S-0162, BCS-S-0163;
BCS-Y-2233..BCS-Y-2239;
`xivl-decomp:config/resource_path_producer.json`.

## Environment and movement subsystems

### SetDalamud s2c 0x0010 selects one of eight scene states

`FUN_004DC690` case `0x10` routes to the zone environment manager
(`MapLayoutElement`, `vftable[9]` = `FUN_0059CED0`, BCS-Y-0541), which stores
the received unsigned byte at `+0xf0` (default `0xFFFFFFFF` = "nothing
pending", set by ctor `FUN_0059EE50`). On the next `MapLayoutElement` tick
(`vftable[6]` = `FUN_0059EBA0`), `FUN_0059CA60` fans the level out to 8
mutually-exclusive scene records (id `0x93` = posted type `0x7E` + `0x15`,
via `FUN_004D7980`/`FUN_004EC080`) - enabling the index equal to the
received level and disabling the other seven - then resets `+0xf0` to `-1`.
The fan-out is one-shot per packet. Values `8..255` pass the `>= 0` gate but
match no index, so they disable all eight ("hide everything"). Weather
(s2c `0x000D`) is a fully independent path: `+0xbb` dirty + `+0xb0`/`+0xb4`
-> `FUN_0059E4D0` -> scene record `0x21`, never touching `+0xf0` - no
weather id can drive the eight-state selector.

The scene thread drains these records in `FUN_004E9700` (BCS-Y-1843).
Record `0x93` passes through `FUN_0060C140` (BCS-Y-1844) and
`FUN_007C93C0` (BCS-Y-1845), which subtracts `0x15` and calls scene actor
vtable slot `+0x274`. For `MapLayoutActor` (BCS-Y-1863), that slot is
`FUN_0062CDA0` (BCS-Y-1860). Case `0x7E` changes the selected bit at
`MapLayoutActor+0x358` through `FUN_0062B7B0` (BCS-Y-1861), then
`FUN_0062AEB0` (BCS-Y-1862) recomputes visibility for
`sgrp_meteor` and `sgrp_meteor117` through `sgrp_meteor123` under
`sky_celestial`. The client identifies eight meteor scene groups. It does
not prove that all eight contain distinct growth stage visuals.

`_getHydaelynMoon` (registrar `FUN_00752F30`, impl `FUN_00707C00`) is a
separate path: its body is a pure `(clock / 0x1068 & 0x1f) + 4 >> 2` time-derived
8-phase value feeding `MoonPhaseIconControl`, unrelated to `+0xf0`.

Refs: [xivl-captures:derived/payload_layouts.json](https://github.com/XIVLegacy/xivl-captures/blob/main/derived/payload_layouts.json) (s2c 0x0010).
Vftable: `Application::Main::Element::Map::MapLayoutElement::vftable` at
0x00FAAD88. BCS-Y-0279, BCS-Y-0541, BCS-Y-0661, BCS-Y-1843..1845,
BCS-Y-1860..1863.

### Auto-run is client-only movement state, cancelled by per-frame geometry only

The local player's auto-run flag is bit 3 (`0x08`) of the dword at `+0x04` of
the CharaActor motion controller
(`Application::Scene::Actor::Chara::CharaActor`, vftable 0x00FC0D34,
BCS-Y-1846; `CharaActor+0x169` is the companion latch byte and `+0x168`
the separate walk/run move mode) - Scene-layer state, not Element-layer state -
read by `FUN_007A4610` (BCS-Y-1839) and written only by `FUN_007B04A0`
(BCS-Y-1840). There is no wire field and no s2c opcode carrying it.
`RaptureCommands.MoveCharacterAutoRun` reaches the CharaElement input
listener `FUN_00589490` (BCS-Y-1838), which raises scene op `0x20` through
`FUN_004D7980` (BCS-Y-1083); delivery crosses `Sqex::Thread::Queue<ScenePacket>`
to the Scene-layer dispatcher `FUN_007C93C0` (BCS-Y-1845), landing on
`FUN_00662D30` (BCS-Y-0838, case `0x20`) - a sixth, client-internal,
input-sourced dispatch fabric distinct from the wire-side patterns above.
`FUN_007B04A0` has exactly three callers: the keybind handler
(`FUN_00662D30`), the camera-relative move-input handler (`FUN_00618CB0`,
BCS-Y-1842, clears on a null stick vector), and the per-frame movement
update `FUN_00665220` (BCS-Y-1841). The cancel in the movement update is
purely geometric: auto-run survives only while direction-cosine terms stay
within thresholds read from `.rdata` (`0.8`, `0.7`, `-0.7`) against the
frame's movement vector. Static reachability from
every s2c packet-apply function to all four functions adjacent to auto-run
returns no path. Enumerating all 190 `FUN_004D7980` call sites by pushed op
id shows scene op `0x20` is raised from exactly one address in the binary
(the keybind handler). No packet handler can cancel or set auto-run other
than the zone-teardown paths forcing it on (op `0x22`) during a full
zone unload - not an in-place seam crossing.

Refs: field scan over displacement `0x168`/`0x169`; reachability via
`build/callgraph.json`. BCS-Y-0808, BCS-Y-0838, BCS-Y-1083,
BCS-Y-1838..BCS-Y-1846.

## Lua coroutines and deferred execution

### Deferred event execution uses native C++ state machines, not Lua coroutines

The deferred event-condition path fires Lua callbacks (`_onPreEvent`,
`_onPostEvent`, `_onTalkEvent`, `_onPushEvent`, etc.) via native C++ state
machines: `FUN_00897310` (block events) and `FUN_008955C0` (non-block queue
walker), holding current/continuation pointers at owner `+0x08`/`+0x0c`.
The handoff store is a two-slot 0x54-stride callback table (BCS-S-0037
`EventConditionCallbackSlot`); non-block events use 0x2c list nodes
(BCS-S-0038 `EventExecutionQueueNode`) at owner `+0x14`.

Stock Lua 5.1 coroutine bodies do exist in the binary: `FUN_00DCFD30`
(`lua_resume`, anchored by the `cannot resume` diagnostic) and
`FUN_00DCF7D0` (`lua_yield`, anchored by the `attempt to yield across
metamethod/C-call boundary` diagnostic); client wrappers are BCS-Y-0477 and
BCS-Y-0478, with a shared internal Call-or-Resume helper BCS-Y-0482. So
coroutines exist in the binary. They are not the mechanism behind deferred
event continuation. Their observed uses are described below.

Refs: `manifests/deferred_scheduler_findings.json`,
`manifests/negatives_verification_findings.json`. BCS-Y-0470..BCS-Y-0478,
BCS-Y-0482;
BCS-S-0037, BCS-S-0038.

### The Lua coroutine consumer surface is fully attributed to three mechanisms

Three primary uses account for every coroutine yield/resume pair in the
binary:

1. **Async script require.** `_luaGameEngineRequire(path)`
   (BCS-Y-0480, `FUN_00D08A10`) yields the calling Lua thread when the
   target `.prog` resource is not yet loaded; the LPB loader
   (BCS-Y-0466, `FUN_00D0FD70`) drives the load, and completion resume
   (BCS-Y-0481, `FUN_00D0C070`) pushes `"require"` plus the loaded module
   and resumes.
2. **Timed/scheduled waits.** `_wait` (BCS-Y-0485, impl `FUN_006DBCB0`,
   1218 corpus refs across 219 scripts) and `_waitForCharaSchedulerFinished`
   (BCS-Y-0486, impl `FUN_006E4B40`, 159 refs) yield through the engine's
   universal Lua-side N-API dispatcher `FUN_00D08000` (BCS-Y-0495); its
   yield path `FUN_00D04DA0` (BCS-Y-0496) is not a specific API - it runs
   for every registered-method call and yields when the native impl signals
   it. The resume side of `_wait` is the update loop `0x00CF1B50`, see
   [scheduler and item natives](scheduler-item-native-contract.md). The timer
   scheduler `FUN_00CEF510` (BCS-Y-0497) with `FUN_00CCEAC0` (BCS-Y-0498) is
   not a resume path. It calls `_onLoop` at each stored interval, see the
   [interval scheduler](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/script/loop-interval-scheduler.md).
3. **Public Resume API.** `Component::Lua::GameEngine::LuaThreadImpl::Resume`
   at `FUN_00CCF290` (BCS-Y-0479, confirmed by diagnostic string).

Refs: `manifests/coroutine_caller_scan_findings.json`,
`manifests/coroutine_caller_scan_l2_findings.json`,
`manifests/high_signal_napi_attribution_findings.json`. BCS-Y-0466,
BCS-Y-0477..BCS-Y-0482, BCS-Y-0485, BCS-Y-0486,
BCS-Y-0495..BCS-Y-0498.

## Lua N-API surface

### The bound N-API surface is broader than shipped-script usage

The zero-caller survey compared a 387-entry snapshot of
`manifests/lua_api_index.json` with the shipped Lua corpus (2671 scripts) and
found 58 N-APIs with zero shipped callsites of any kind
(identifier, string literal, or bind-table init); 4 are naming artifacts,
leaving 54 genuine client-local stubs clustering into five structural
groups:

| Group | Count | Examples | Why zero-caller |
|---|---:|---|---|
| Systems registered in the binary but unused by shipped scripts | 15 | `_getAchievement`, `_hasAchievementTitle`, `_getHamlet`, `_getHydaelynDay`, `_getExtendedTemporary*` (5), `_getEntrustItem`/`_count*` | present in the engine without Lua-side wiring in 1.23b |
| Position/direction primitives | 7 | `_getPosition`, `_setPosition`, `_getDirection`, `_setDirection`, `_getLocation`, `_turnClientDir`, `_setPositionDirectionInn` | called from C++ engine internals; scripts use higher-level move/teleport ops |
| Engine callbacks no shipped script implements | 7 | `_onCancelJobQuestComplete`, `_onChangeNetStat`, `_onChatMessage`, `_onJobQuestComplete`, `_onUpdate`, `_onUpdateGroup`, `_updateGroup` | registered but no class table assigns a handler in 1.23b |
| Server-RPC base names | 2 | `_doServerOn`, `_callServerOn` | scripts only call typed variants (`_doServerOnTalk` etc) |
| Misc per-feature getters/setters/predicates | 23 | `_setActorExtraStat`, `_getActorExtraStat`, `_isMapObj`/`_initAsMapObj`, `_setNameplateGauge`, `_isEnmity`, `_isPushing`, debug/dev hooks, `_callSuperClassFunction` | per-feature bindings unused by shipped content |

The surveyed shipped scripts contain no call site for these 54 APIs.

Refs: `manifests/zero_caller_napi_survey_findings.json`. At the survey snapshot,
the corpus join compared
[xivl-client-scripts:lua/napi_index.json](https://github.com/XIVLegacy/xivl-client-scripts/blob/main/lua/napi_index.json)
(329 called) with the then-current `manifests/lua_api_index.json` (387
catalogued).

### Corpus reconciliation separates missed N-APIs from Lua-side names

Scanning the 2671-script corpus for underscore-prefixed identifiers yields
1009 distinct names. After subtracting the 387 catalogued APIs and 467
script-defined Lua helpers, 622 corpus-called names had no catalog entry. 8
were heavily-used engine APIs the catalog had missed:

| Missed API | Refs | Attribution |
|---|---:|---|
| `_runCharaScheduler` | 5230 | BCS-Y-0483, impl `FUN_006E48A0`, reg `FUN_0072F850` |
| `_defineClass` | 2435 | BCS-Y-0484, impl `FUN_006DCC30`, reg `FUN_0073C270` |
| `_wait` | 1218 | BCS-Y-0485, impl `FUN_006DBCB0`, reg `FUN_0072E0B0` |
| `_string` | 341 | BCS-Y-0490, stdlib alias (`FUN_0078FC90`) |
| `_math` | 179 | BCS-Y-0490 |
| `_waitForCharaSchedulerFinished` | 159 | BCS-Y-0486, impl `FUN_006E4B40`, reg `FUN_0072FC40` |
| `_defineBaseClass` | 139 | BCS-Y-0487, impl `FUN_006DCCA0`, reg `FUN_0073C3C0` |
| `_printLog` | 122 | BCS-Y-0488/0489, two registration sites |

A bulk `.rdata` string search across the remaining 21 top-rank candidates by
reference count produced 7 string matches, 4 of them cataloguable. The 14
candidates with no `.rdata` match do not support a C++ binding. Confirmed
stdlib aliases (`_floor`, `_gsub`,
etc.) are Lua-side assignments (`_floor = math.floor`) with no C-side
registration, and class methods like `_ask`/`_bindWork` are user-defined
script methods registered through `_defineClass`/`_onLoop.__newindex`
paths, living as Lua-string constants in bytecode rather than C-strings in
`.rdata`. The resulting `lua_api_index` contains the confirmed C++ bindings
found by this reconciliation. Unexamined candidates remain leads.
The FFXIV 1.23b client also replaces four Lua stdlib functions (`assert`,
`error`, `pcall`, `type`), with the original `pcall` preserved as `_pcall` -
any analysis assuming stock Lua 5.1 stdlib semantics for those 4 names is
incorrect.

Refs: `manifests/corpus_napi_residual_findings.json`,
`manifests/high_signal_napi_attribution_findings.json`,
`manifests/bulk_napi_classification.json`. BCS-Y-0483..BCS-Y-0494,
BCS-Y-0500..BCS-Y-0502.

## Lua Game Engine (LGE) class substrate

### LGE exposes five Lua metatables over one C++ storage substrate

The Lua Game Engine class system underlying `_defineClass` and
`_defineBaseClass` exposes five metatables. The catalog models five inner
struct shapes; BCS-S-0041 through BCS-S-0045 remain `hypothesis-strong`.

| Role | Metatable | Inner size | BCS-Y | BCS-S |
|---|---|---:|---|---|
| Class instance | `FUN_00D20B00` | caller-allocated; minimum +0x68 = 104 bytes | BCS-Y-0505 | BCS-S-0041 `LGEClassInstanceInner` |
| Memory pool wrapper | `FUN_00D208A0` | 0x28 | BCS-Y-0506 | BCS-S-0042 `LGEMemoryPoolInner` |
| Member descriptor | `FUN_00D207A0` | 0x54 | BCS-Y-0507 | BCS-S-0043 `LGEMemberDescriptorInner` |
| Indexed container | `FUN_00D20540` | 0x5c | BCS-Y-0508 | BCS-S-0044 `LGEIndexedContainerInner` |
| Cursor/pair entry | `FUN_00D20670` | 0x08 | BCS-Y-0509 | BCS-S-0045 `LGECursorInner` |

Entrypoint: `_onLoop` (BCS-Y-0501), whose `__index` (`FUN_00d085b0`) calls
`FUN_00d1ce10`, which installs `FUN_00D20B00` as the metatable for new class
instances. Every instance carries 3 allocator pools at `+0x60`/`+0x64`/`+0x68`
- `save`, `temp`, and `sync`. `FUN_00d272d0` is the single generic member-write
chokepoint used by both `D207A0::__newindex` and `D20540::__newindex` - the
one point where Lua-side mutation crosses into C++ class state.

The C++ storage substrate confirmed by RTTI is
`Component::Lua::GameEngine::Work::MetamethodArray2D` (vftable refs in
`FUN_00d2e360`/`FUN_00d2e2d0`/`FUN_00d2e4d0`; BCS-S-0046 documents the C++
layout). The `+0x60`/`+0x64`/`+0x68` scope pointers are 3
`MetamethodArray2D::Impl` pointers - the first dimension of the 2D array,
with member descriptors as the second. `FUN_00d16cd0` dispatches member
lookups across the 3 scopes in priority order own (`+0x64`) > save
(`+0x60`) > sync (`+0x68`), tagging the active-dispatch byte at `+0x30`.
`FUN_00d272d0`'s write is a 9-param polymorphic call: vtable `+0x6c` on the
class context validates, then vtable `+4` on the member descriptor performs
the write. The Cursor wrapper (BCS-Y-0509) delegates through the wrapped
`MetamethodArray2D::Impl` vtable. The memory pool wrapper (BCS-Y-0506)
exposes allocator fields read-only.

The registration pipeline starts at `FUN_0078E3A0` (BCS-Y-0398). `_defineClass`
(`FUN_0078C2A0`, called through shim `FUN_006DCC30`) and `_defineBaseClass`
(`FUN_0078C330`, through shim `FUN_006DCCA0`) are byte-identical 134-byte
routines sharing the same registration helpers as the static path
(`FUN_00CC71E0`/`FUN_00CC71F0`). Dynamic method binding
(`_onLoop.SomeName = function()...end`) goes through `FUN_00d07eb0`
(the `__newindex`) -> `FUN_00d07bb0`, which allocates an 8-byte upvalue
pair and pushes a 2-upvalue cclosure. `FUN_00cd77d0` is the LGE
state-to-engine-context resolver used by 21 distinct functions across the
namespace.

Refs: `manifests/d2fxxx_userdata_attribution.json`,
`manifests/lge_substrate.json`,
`manifests/class_registry_bridge.json`. BCS-Y-0398, BCS-Y-0484, BCS-Y-0487,
BCS-Y-0501, BCS-Y-0505..BCS-Y-0524; BCS-S-0041..BCS-S-0046.

## LuaControl class hierarchy and Lua-bridge callback dispatch

### The cataloged control classes share the LuaControl hierarchy

The cataloged C++ control classes that Lua scripts manipulate derive from a
multi-tier hierarchy rooted at `Component::Lua::GameEngine::LuaControl`
(BCS-Y-1394 vftable, BCS-Y-1393 ctor, BCS-Y-1677 TD). `LuaControl` itself
has genuine multiple inheritance: primary chain `LuaControl <- LuaObject`
(BCS-Y-1476, 3 further unenumerated ancestors above it); secondary chain
(offset `+4`) `LuaControl <- LgeBase` (BCS-Y-1477) `<- LgeCommonMemoryAllocator`
(BCS-Y-1478) `<- LgeBasicMemoryAllocator` (BCS-Y-1479, root) - the same
Lua-Game-Engine memory-allocator chain the LGE substrate above uses. The
ctor writes only the primary vftable. The Lge chain is data-only
(no virtual methods) and contributes no vtable write.

`Application::Lua::Script::Client::Control::ActorBase` (BCS-Y-1408/BCS-Y-1496,
ctor `FUN_006DBB70` BCS-Y-1710) is the script-side intermediate tier, with
23 constructor callers associated with the cataloged hierarchy, including the
entire `CharaBase` actor family and 11 sibling "control" classes:
`StatusBase`, `GroupBase`, `ItemBase`, `WidgetHandle`, `Math`, `Global`,
`CommandBase`, `JudgeBase`, `QuestBase`, `String`, `Table`.

**The CharaBase actor chain.** `CharaBase` (BCS-Y-1721, TD 0x012709A4, 232
bytes total) is single-inheritance: `CharaBase <- ActorBase <- LuaControl
<- LuaObject <- LgeBase <- LgeCommonMemoryAllocator <- LgeBasicMemoryAllocator`
(the Lge chain lands at `+4` via a split at `LuaObject`, not multiple
inheritance). `PlayerBase` (ctor `FUN_006ED720`, BCS-Y-1736, vftable
BCS-Y-0185) and `NpcBase` (ctor `FUN_006F3650`, BCS-Y-1737, vftable
BCS-Y-0186) both derive from `CharaBase`. This same
`ActorBase <- LuaControl <- LuaObject <- Lge*` backbone is inherited by
every class in the `Application::Lua::Script::Client::Control::*` tree
(36 classes registered by the class registry below), giving every
Control-namespace instance an embedded Lge allocator subobject at `+4`.

**Tentative state for the 11 control classes.** Each of the 11
control classes (StatusBase and its 10 siblings above) attaches a second
inheritance chain at offset `+0x60`, to one of two sibling "tentative
control" classes under `Component::Lua::GameEngine::`:
`LuaGlobalTentativeControl` (LGTC, per-class transient state, vftable
BCS-Y-1509, ctor BCS-Y-1510) for `StatusBase`, `Global`, `JudgeBase`,
`CommandBase`, `String`, `Math`, `QuestBase`, `Table` (8 classes); or
`LuaTentativeControl` (LTC, singleton transient state, vftable BCS-Y-1515,
ctor BCS-Y-1516) for `GroupBase`, `ItemBase`, `WidgetHandle` (3 classes,
each with a single UI/group container per session). Both
siblings inherit only the same Lge memory-allocator chain
(structural clones of each other) and are routed by a shared RTTI
dispatcher `FUN_00CDCBA0` (BCS-Y-1513). This is a second, independent Lge
allocator subobject - every one of the 11 control classes therefore has
two distinct non-polymorphic Lge allocator scopes: actor-side (via
`ActorBase` at `+4`) and Lua-side (via LTC/LGTC at `+0x64`,
i.e. `+4` of the `+0x60` subobject). `Global` is the sole outlier with a
third Lge scope, via a `LuaThreadEndListenerInterface` (LTELI, see below)
subobject at `+0x68`.

The LTC/LGTC secondary vtable is a shared 34-slot polymorphic interface
across all 11 classes; only 4 of the 34 slots are class-specific in
practice (slot 0 vector-deleting dtor, slot 1 clone/factory - both by
uniform per-class templates. Slots 2 and 6 are overridden by a handful of
classes with internal substructure to walk). Slot 5 is a single
engine-wide shared routine, `FUN_006F6900` (BCS-Y-1530), that fires the
`_onFinalize` Lua callback for whichever class instance calls it (adapts to
runtime class context via the class-registry lookup below, not via 11
separate per-class implementations). Slot 20 is the Lua `_onLoop`
`__newindex` read-only blocker (`FUN_00AB7340`) - the secondary vtable
encodes Lua-bridge metatable handlers as well as C++ methods. The rest are
engine-wide no-op/error stubs shared across all 11 classes.

**Cross-cutting interfaces.** `Component::Lua::GameEngine::LuaThreadEndListenerInterface`
(LTELI, BCS-Y-1480, vftable 0x00FD4F48) is implemented by 6 classes needing
notification when a Lua coroutine ends: `Global`, `CutScene`, an anonymous
cutscene-preview listener, `ClientItemSpreadSheetBinderContainer`,
`Event::FormManager`, `Event::PlayerManager`. `Application::Lua::LuaAppBase`
(BCS-Y-1582) is the root abstract base of a separate family of Lua-bridge
interfaces: `LuaActorImplInterface` (BCS-Y-1049, 90 slots - 1 dtor + 89
pure-virtual, implemented concretely by `LuaActorImpl` BCS-Y-1048),
`Command::CommandInterface` (BCS-Y-1584, distinct from the receiver-class
`CommandInterface`), `SpreadSheetLoadedDataDisappearListenerInterface`
(BCS-Y-1583), `ActorInitializeParameter::DisplayNameResolverListener`
(BCS-Y-1585), and two `InterfaceToSqwt::*` Lua-to-Sqwt-UI bridge classes
(BCS-Y-1586, BCS-Y-1587).

**Lua class registry.** `FUN_0078E3A0` (BCS-Y-0398) registers exactly 36
named classes at engine init, split into two registration styles by
trampoline (`FUN_00CC71E0` BaseClass-style, `FUN_00CC71F0` LGTC-style), both
funneling into the class-table find-or-create routine `FUN_00CD8870`
(BCS-Y-1670). Of the 36, 14 have no C++ RTTI type descriptor anywhere in
the binary (`OtherArea`, `SystemBaseClass`, `ProgDebugBaseClass`,
`WorldBaseClass`, `ZoneBaseClass`, `ImportantItemBaseClass`,
`MoneyItemBaseClass`, `NormalItemBaseClass`, `GameDataBaseClass`,
`CommandDebuggerBaseClass`, `CommandDebuggerFUNCBaseClass`, and the 3
`CommandDebuggerGM`/`DEV`/`TEST` user-mode variants) - these are
abstract Lua-bridge bases that exist only as named registry slots for
Lua-script-defined derived classes to declare against; the sole C++
implementation behind all 3 CommandDebugger variants is
`Application::Lua::Script::Client::Control::CommandDebuggerBase` (vftable
0x00FD510C), with the 3 variants existing purely as Lua-defined permission
wrappers.

**Callback dispatch.** The primary synchronous Lua-fire dispatcher is
`FUN_00CC7A90` (BCS-Y-0399), reached by 79 distinct fire sites covering 67
named Lua events (actor lifecycle - `_onInit`, `_onFinalize`; network -
`_onReceiveDataPacket`; update - `_onUpdateWork`; state-change -
`_onChangeJob`; pre/post hooks - `_onPreWarp`/`_onPostWarp`; UI, input,
cancellation-cascade, and per-feature events). Every fire site shares the
signature `FUN_00447260("<event_name>", DAT_00f67298)` immediately followed
by `FUN_00CC7A90(this, &str, &args)`; the dispatcher resolves the
runtime-class-specific handler via `FUN_00CD7A30` (BCS-Y-1581), which reads
a per-instance class-identity pointer. A rarer alternate synchronous path
(`FUN_00CD25C0`, BCS-Y-1685, 1 fire site: `_onCommand`) and two scheduled
paths complete the fire-site inventory: a microsecond-resolution and a
millisecond-resolution red-black-tree scheduler, each rooted in a
`Component::Lua::GameEngine` singleton (BCS-Y-1691, 552 bytes, the true
owner of the per-instance class-identity fields used throughout this
dispatch surface - not `LuaControl` or `CharaBase`, both of which are
too small to hold those field offsets). The millisecond-scheduled path
uses a separate dispatch core, `FUN_00CCEAC0` (BCS-Y-1697), routing through
4 callback-type branches. It calls
[`_onLoop` intervals](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/script/loop-interval-scheduler.md).
`_onTimer` expiry does not use it. It comes from the other scheduled path,
`0x00CF63E0`, through `0x00CCF7D0`, see
[common timer expiry](https://github.com/XIVLegacy/xivl-decomp/blob/main/docs/script/timed-inform-widgets.md#common-timer-expiry-and-_ontimer).
The tick
chain that drives all of this is Scene-driven, not a raw per-frame call:
`Application::Scene::SceneThreadImpl` embeds a
`Sqex::Thread::Queue<ScenePacket>` message channel (vftable 0x00F931C0);
its drain dispatches each `ScenePacket`'s tick slot into
`Application_FrameTick` (BCS-Y-1711) -> `LuaFrameTick` (BCS-Y-1701) ->
`LuaTickOrchestrator` (BCS-Y-1694) -> the two scheduler ticks.
`Application::Main::MainModule` embeds a parallel
`Sqex::Thread::Queue<MainPacket>` for the s2c Actor-cluster async tier
described in the wire-dispatch section above; `Sqex::Thread::*` is a
reusable primitive namespace (`Mutex`, `Thread`, `ThreadManager`,
`ReadWriteLock`, plus 6 `Queue<T>` instantiations for Scene, Main, async
work, resource loading, install-writer, and HTTP event channels).

Refs: `manifests/symbols.json` (BCS-Y-1393..BCS-Y-1813 span this hierarchy).
BCS-Y-0135, BCS-Y-0185, BCS-Y-0186, BCS-Y-0279, BCS-Y-0314, BCS-Y-0398,
BCS-Y-0399, BCS-Y-0537, BCS-Y-0538, BCS-Y-1048, BCS-Y-1049, BCS-Y-1056,
BCS-Y-1393..BCS-Y-1410, BCS-Y-1476..BCS-Y-1480,
BCS-Y-1496..BCS-Y-1520, BCS-Y-1529..BCS-Y-1553, BCS-Y-1557,
BCS-Y-1569..BCS-Y-1587, BCS-Y-1670..BCS-Y-1743;
BCS-S-0046..BCS-S-0049.

### Ordinary text supports an exact-build paired consume boundary

Retail Lua routes each `DesktopWidget.executeTextCommand` invocation through
`_parseTextCommand`. Parser success proceeds to retail command execution.
Parser failure immediately calls `chat` with the original line; `chat` resets
temporary chat mode, validates the line, converts pronouns, and invokes
`_chat`. Deferred target selection can later invoke `executeTextCommand` again
with its saved line, so the unit proved by the script is an invocation rather
than a physical Enter keypress.

The parser core at `FUN_0056E380` is the closest native point that sees the
complete original line. It is `__thiscall`-shaped, receives a borrowed narrow
NUL-terminated string and caller-owned 16-byte output, returns success in
`AL`, and uses `RET 8`. Exact character encoding and the dispatch thread remain
unresolved. Returning false without writing the output selects the existing
Lua chat fallback; by itself this does not consume the line.

The fallback now has an exact native identity. Registration owner
`FUN_00743D80` binds `_chat` to code label `0x006DE7D0`. The label loads the
ECX object's vtable entry at byte offset `0x10C` and tail-jumps to it. MyPlayer
vtable `0x00FD785C` resolves that slot to `FUN_006E91F0`. The target is a void
`__thiscall`-shaped `PlayerBase` member over `ExecuteParameters const&`, ends in
`RET 4`, extracts the converted text and chat mode, and only then enters the
channel builders. Returning from the thunk before its tail jump is therefore
an application-level pre-builder consume action. No target local has been
constructed at that point, and Lua has already reset temporary chat mode.

Together these points provide a bounded exact-build contract. A parser detour
may recognize an ASCII custom command, run the extension, set a thread-local
pending token, and return parser failure. The next same-thread `_chat` thunk
clears that token and returns with `RET 4`; calls without a token execute the
original thunk. Every unrecognized parser call also executes the original
parser with unchanged arguments. Both detours must be installed atomically
only after the executable identity and unique byte signatures pass. This
contract does not fabricate a retail command id and does not touch WndProc,
keyboard input, packet data, builders, or the queue forwarder.

The command lifecycle callbacks are a separate surface. Event command slots
fire `_onCommandRejected`, `_onPreCommand`, `_onPostCommand`, command/event
notifications, and `_onCommandCancel` as void Lua callbacks. Cancellation state
at `ExecutionClientSideBlockEvent+0x1D`, `+0x20`, `+0x21`, and `+0x28` governs
an already-created event. No callback result or field was found that selects
the earlier text execute-versus-chat route.

The static verdict is GO only for the paired pinned-build boundary. A
five-input diagnostic census must still prove same-thread ordering, absence of
intervening reentrant `_chat`, exact hit counts, and byte-identical forwarding
for ordinary chat, a known retail command, an unknown slash command, and a
deferred retail command. Any mismatch rejects the pair. The signatures,
complete hook contract, lifecycle evidence, and required counters are
canonical in the manifest.

Refs: `manifests/text_command_ingress.json`; BCS-Y-0163, BCS-Y-2016,
BCS-Y-2230..BCS-Y-2232, BCS-Y-2240.

## Scene camera and shader boundary

On the measured route, a maintainer-reported 12,000-frame runtime trace read
`D3DTS_VIEW` immediately before overlay drawing and observed the identity
matrix while scene-camera motion remained visible. This supports a
shader-driven-camera inference for that route; it does not establish the
shader data-flow path. The static client has a separate vertex-shader constant
task at `0x00435200..0x0043521F`:
it calls the `IDirect3DDevice9::SetVertexShaderConstantF` vtable slot with a
start register, vector count, and a float-data pointer stored at task offsets
`+0x04`, `+0x08`, and `+0x0C`. No proven data-flow edge currently joins a
scene-camera value to this task, so the camera matrix register is unknown.

A separate anonymous indexed shader-parameter path is also known.
`FUN_00419020` (BCS-Y-2246) passes a pointer through `FUN_00419B60`, then
submits it with count 4 through the conditional parameter wrapper
`FUN_00422F90` (BCS-Y-2247), which invokes an unresolved virtual setter. An
anonymous render-path function at `0x00C48AB0`, reached by `FUN_00C28B80`,
submits object values at `+0x60` and `+0x20` with indices 2 and 1, followed by
a computed local value with index 0. These are matrix-like candidates, not
proven matrices. Their concrete owner, semantics, path to the raw
shader-constant task, and any edge from CameraActor remain unresolved.

`Application::Scene::Actor::System::CameraActor` has vftable `0x00FB906C` and
an exact allocation size of `0x490`. The callback registered as
`UPDATE_CAMERA_RAPTURE` (`0x004E8B50`, BCS-Y-2242) calls its update at
`0x006195D0` (BCS-Y-0832). The active FPS and TPS context updates
(`0x007F31A0` and `0x007F3BA0`, BCS-Y-2243 and BCS-Y-2244) consume a float
delta and write two four-dword endpoint records at CameraActor `+0x330` and
`+0x340`. The common builder at `0x00617A80` (BCS-Y-0851) derives three
sixteen-float transform records at `+0x210`, `+0x250`, and `+0x2D0`, then the
outer update writes another sixteen-dword record at `+0x370`. The singleton
used near the end of the builder is not identified by the retained evidence;
those calls do not prove a graphics-renderer connection.

CameraActor vfunc 34 at `0x0060E7B0` (BCS-Y-2245) copies only the four dwords
at `+0x310..+0x31C`. It is an endpoint getter, not a 4x4 matrix getter. The
adjacent methods `0x00620A80..0x00620D00` likewise set or get two four-dword
records on an attached object; their view/projection meaning is not proven.

No render-only hook seam is established. The callback dispatcher and exact
update-versus-draw order are unresolved, static evidence does not distinguish
simulation cadence from rendered-frame cadence, and no shader upload has been
correlated with any CameraActor record. A valid continuation must measure
ordered callback/draw/constant-upload hits and correlate the constant register,
count, and float values with the known CameraActor fields while render and
simulation rates vary independently. Until then, none of these fields is safe
to interpolate, and the retail 30 FPS limit remains the supported workaround.

Refs: `manifests/shader_camera_boundary.json`; BCS-Y-0831, BCS-Y-0832,
BCS-Y-0851, BCS-Y-2241..BCS-Y-2248.

## Player model and NamePlate render boundary

The bounded retail capture excludes CameraActor as the correction target:
CameraActor update runs once per presented frame, and inverting the row-major
view record at CameraActor `+0x250` shows smooth camera world Y at 60 FPS. The
local video is not repository evidence. The remaining hold is on the
player/model side.

`SceneObject::Actor` owns a ModelObject pointer at `+0x0C` and registers an
`UPDATE_MODEL_TRANSFORM` callback. Its virtual target at `0x00A5FF60`
(BCS-Y-2251) takes one ignored stack argument and ends in `ret 4`. Its two
attached-source branches construct a 0x40-byte record and necessarily call
ModelObject slot 26 at `0x008DEC70` (BCS-Y-2253). The normal CharaActor factory
creates a `RaptureModelObject` whose slots 7, 13, 25, and 26 match the base
implementations; the statically constructed vtable has no slot-26 override.

The follow-up capture identified the local ModelObject vtable as `0x010653A4`
and confirmed slots 7, 13, 25, and 26 as `0x00A61620`, `0x008DE970`,
`0x008DE790`, and `0x008DEC70`. Actor `+0x48` was non-null but its `+0x20`
member was null, so the callback took the Actor `+0x18` fallback and never
entered slot 26. On all 103 observed source-change/publication-hold frames,
slot 13 received the preceding published Y and copied it over the newer
ModelObject `+0x30` Y. Slot 25 then rebuilt the cache and supplied the exact
record passed to the Drawable setter. The hold therefore existed before slot
13; neither slot 13 nor slot 25 introduced it.

The normal CharaActor slot-68 target at `0x007CD360` (BCS-Y-2262) constructs a
RaptureCharacterProxy and RaptureCharacterController and stores the controller
at Actor `+0x18`. Both the base and Rapture controller vtables use `0x00A68000`
(BCS-Y-2266) for slot 10 and `0x008D5570` (BCS-Y-2267) for slot 29. In those
static types, slot 10 consumes the pending operation selected by controller
`+0x0C`: 1 is absolute, 2 is relative, 3 is direct, and 0 performs no proxy
update. It clears the selector after dispatch, and slot 29 returns controller
`+0x04` to `0x00A61130` (BCS-Y-2258). The controller capture confirmed the live
controller vtable `0x00FEE17C`, proxy vtable `0x00FEE210`, and these slot
targets. Selector 1 and the new source Y reached proxy slot 1 on every
captured held frame; an empty controller queue did not introduce the hold.

In the normal static construction path, controller `+0x04` is a
CharacterProxy and proxy `+0x2C` is a 0x48-byte Phieg RigidBody, not the
position record itself. The RigidBody indexes a separate 0x70-byte pool record
through `+0x10` and `+0x14`. Reader `0x00AFA220` (BCS-Y-2268) copies
`[X, Y, Z, 1]` from the first 16 bytes; writer `0x00AFA160` (BCS-Y-2270)
updates those lanes and clears the word at record `+0x64`. Known
RaptureCharacterProxy slots 1 and 2 reach that writer through `0x007D8080` and
`0x007D8E90` (BCS-Y-2274 and BCS-Y-2275). None of slot 10, `0x00A61130`, the
reader, or the writer contains a timer or frame-divider gate. The controller
capture paired the held-Y writer with return address `0x007D77B7` inside
`0x007D70D0` (BCS-Y-2287), reached through the segmented-displacement helper
`0x007D77E0` (BCS-Y-2286) from proxy slot 1.

The completed vector-adjustment capture identified the zero-dY producer on
all 261 captured source-change/publication-hold frames. Negative-projection
removal at `0x007D75C5..0x007D75D3`, selected by branch `0x007D75C3`, changed
nonzero dY to exact positive zero. The projection scalar equaled the input dY
bit-for-bit. Recursion at `0x007D7779` received zero dY, and the terminal
`0x007D77B2 -> 0x00AFA160` call received the preceding RigidBody Y plus zero.
Threshold correction at `0x007D7646` changed dY but never zeroed it in this
capture. Projection and recursion also occurred on non-held frames, so this
is not a held-frame-only cadence gate. This arithmetic does not establish
that the adjustment is incorrect or identify surface-normal, floor-projection,
or timing semantics for the opaque record vectors. Capture accounting,
final-writer versus whole-Present counts, and pairing limitations are canonical
in `manifests/player_render_boundary.json#proxyAdjustmentRuntime`.

The controlled-actor tick at `0x006679C0` (BCS-Y-0808) samples a separate
four-float record through CharaActor slot 34. That slot resolves through
`0x00A5F8A0` and ModelObject slot 17 to ModelObject `+0x30`. At 60 FPS the
source Y changed on 493 of 533 transitions while published Y changed on 358;
135 source-change frames retained the preceding publication. At 30 FPS the
corresponding counts were 259, 241, and 18. The callback and both publication
functions ran once per Present. Three exactly matched register-0/count-16
vertex-constant tasks consumed the preceding drawable publication on observed
player-draw frames, but the individual task owner remains unresolved.

The Drawable setter calls `0x00C579A0` (BCS-Y-2288) after copying the transform.
That function reads nine float lanes from the same Drawable and updates only
bit `0x40` at `+0xA0` from a sign comparison. It has no callees or stores other
than Drawable `this+0xA0`. This proves the extent of this one side effect, not
that other Drawable consumers are feedback-free or that the setter is a
just-before-draw boundary.

NamePlate follows a separate presentation path. CharaElement per-actor tick
`0x0058DF90` invokes slot 13 at `0x006A3560` (BCS-Y-2257) on its inline
NamePlate subobject at `+0xBA0`, passing the CharaElement pointer. That function
reads the index-1 RGBA color at NamePlate `+0x78..+0x84`, publishes changed
color through `0x00938020`, and copies it to the comparison cache at
`+0x98..+0xA4`. Both records stayed constant during movement, ruling out those
color records but not every indirect helper reached by slot 13. Slot 19 at
`0x006A2A60` only updates a flag at NamePlate `+0x190`. NamePlate `+0x194` is
an opaque pointer used by UI helpers; its ownership and the exact later
world-to-screen writer remain unidentified. Slot 23 at `0x006A2E60`
(BCS-Y-2290) calls slot 20 at `0x006A2A80` (BCS-Y-2289), then conditionally
reads float32 at the `+0x194` pointee's `+0x1AC` and returns its integer
conversion. Slot 20 checks only bit `0x04` at NamePlate `+0x190`.
Slot 23 has no direct pointee null check. `0x00796D50` consumes its return and
passes an adjusted float derived from that integer to `0x00923FE0`.
The constructor initially clears `+0x194`, then copies the opaque UI pointer
from `+0x120` to `+0x194`. This scalar's producer, concrete pointee type and
position semantics are not established by the getter or UI handoff.

No safe correction seam is proven. The RigidBody record is physics-owned, and
the confirmed fallback slot 13 overwrites shared
ModelObject `+0x30`, which the controlled actor path also samples. Drawable
publication is downstream, but absence of feedback and the moving NamePlate
consumer are not proven. The operation-attribution question is closed for the
completed capture; no additional probe is requested. The remaining ownership
and NamePlate gaps are canonical in the manifest.

Refs: `manifests/player_render_boundary.json`; BCS-Y-0808, BCS-Y-1024,
BCS-Y-2249..BCS-Y-2280, BCS-Y-2286..BCS-Y-2290.

## Sqwt UI framework

### Sqwt UI factories construct elements and subscribe handlers

The cataloged Sqwt UI Element classes (`LuaDebugLog`, `LuaDebugSelect`, `FormElement`,
`XamlElement`, `CameraElement`, and the broader Element-namespace tree)
instantiate through a standard 3-layer pattern: a heap factory
(e.g. `FUN_00533840` for `LuaDebugLog`, `FUN_00533940` for `LuaDebugSelect`)
that allocates a class-specific size and calls the ctor, reached
exclusively via function-pointer table dispatch (zero instruction-level
callers); an owner ctor that chains to the parent ctor, writes its own
primary and MI-secondary vtables, zero-initializes fields, loads its form
definition, constructs one or more `EventHandler<Owner,EventArgs>` delegates,
and subscribes each. The subscription call itself,
the event source's secondary vtable at `+0xB4`, slot `+0x28`, with the event
id global and handler instance.

The `+0xB4` access is the literal MSVC multiple-inheritance secondary
vtable at that byte offset (not a pointer to a separate interface object).
`Sqwt::UIElement` has 8 RTTI base classes across two chains: primary
(offset 0, 6 deep) `UIElement <- Sqwt::Media::Visual <- Sqwt::DependencyObject
<- Sqwt::DependencyObjectBase <- Sqwt::AllocatorBase <- Sqwt::Object` (root);
secondary (offset `+0xB4`, 2 deep) `Sqwt::InputElement <- Sqwt::IInputElement`
(interface root). The class names and topology are Windows Presentation
Foundation's `System.Windows.*` hierarchy re-implemented in C++: SQEX
hand-rolled a WPF-shaped UI framework for the FFXIV client, and slot `+0x28`
within the `+0xB4` `InputElement` secondary vtable is the `IInputElement`
subscribe method, parallel to WPF's `UIElement.AddHandler(RoutedEvent, Delegate)`.

In the client Element hierarchy, concrete classes such as `LuaDebugLog` inherit
`Application::Main::Element::XamlElement`, which composes (has-a, not
inherits) `Application::Main::RaptureElement`; `RaptureElement` in turn
inherits `Sqwt::InputElement` - the point where the Element tree and the
Sqwt-side widget tree (Window, ListBox, Button, ScrollBar,
etc., all deriving `Sqwt::FrameworkElement <- Sqwt::UIElement <- Sqwt::InputElement`)
converge on a shared deep base.

Refs: BCS-Y-1330..BCS-Y-1334, BCS-Y-1375..BCS-Y-1392,
BCS-Y-1499..BCS-Y-1508. The LuaControl hierarchy above uses the same fixed
secondary-vtable pattern at `+0x60` for LTC/LGTC.

### Sqwt uses a separate event source registry for each channel

Rather than one unified map, each Sqwt event channel has its own
static-address registry container (a small `std::_Tree`-based structure);
the lookup wrapper takes the channel registry as its `this` argument, with
no separate key argument - channel selection is the choice of which
registry global to pass. Lookup is RTTI-typed per consumer: raw lookup
(`FUN_0053E480`, BCS-Y-1355) returns the registry value untyped; typed
wrappers (`FUN_0053E580` `FindAsWindow` BCS-Y-1356, `FUN_0053E7C0`
`FindAsListBox` BCS-Y-1358) `dynamic_cast` the result via the universal
MSVC RTTI helper `FUN_009DA6CC` (BCS-Y-1359), returning null on a type
mismatch rather than dispatching incorrectly. The subscribe-side event-id
(the global passed to the `+0xB4`/`+0x28` subscribe call) is a separate
per-channel global from the lookup-side registry key: lookup finds the
source object, the event-id identifies the broadcaster for the subscriber
list.

Refs: BCS-Y-1355..BCS-Y-1359, BCS-Y-1370..BCS-Y-1374.

## Real implementations with no static caller are structurally legitimate

A non-trivial function body with no static caller chain reaching wire
arrival is not, by itself, a sign of incomplete analysis. Three
independent surface types converge on the same conclusion: a receiver
class with complete RTTI/vtable/ctor/Lua-registration but zero callers
anywhere on its factory (`SetCommandEventConditionReceiver`, real body,
factory ctor `FUN_0089D400` has 0 callers across the binary). Vtable slots with a
real body but zero static dispatch site under either an operand-scalar or
absolute-VA reference search (`NullActorImpl::vftable` slots 72/73/81); and
a utility function whose callers are all client-internal, none arriving
from the wire (`FUN_00578540`, a party-marker utility with 4 callers, none
of them packet-receiver entry points). The MSVC C++ build emits whole
vtable layouts. Per-slot dead code is not stripped, and a receiver class can
survive in the binary without a factory site. Where a body is
real but has zero static callers,
static analysis alone cannot distinguish dead code from a runtime-computed
dispatch mechanism it cannot see (for example a method-name hash indexing
the vtable) - that distinction requires runtime instrumentation.

Refs: BCS-Y-0162, BCS-Y-0945, BCS-Y-0946, BCS-Y-1032, BCS-Y-1037.
