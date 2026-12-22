# Director hamlet score wait native

`_waitForHamletDefenseScore` has a registered callback that does nothing.
Despite its name it does not wait for the score. These are static facts about
client marshalling, not about hamlet defense rules or server behavior.

Input is the retail `ffxivgame.exe` pinned by
[`manifests/retail_inputs.json`](../manifests/retail_inputs.json), image base
`0x00400000`. `STATIC` is read from instructions or data at the cited address.
`MEASURED` is counted in the installed client scripts.

## Registration

`STATIC`. The `DirectorBase` switchboard `0x00758260` calls the registrar
`0x0073C120` at `0x007582D4`. The registrar passes the address `0x006DCB00` to
the binder helper `0x00726D50` and registers the result under the name string
at `0x00FD7338`. The registrar row is also in
[`manifests/dat_prefix_attribution.json`](../manifests/dat_prefix_attribution.json).

## Callback

`STATIC`. The routine at `0x006DCB00` is the single instruction `ret 4`
(bytes `C2 04 00`). It reads nothing, pushes no Lua value, changes no client
state and requests no yield. The only references to the address found in the
analyzed image are the two in the registrar.

## Script side

`MEASURED`. `director/directorbaseclass_u` declares
`_waitForHamletDefenseScore_inl`, which names
`_waitForHamletDefenseScore_cpp`. No script in the installed corpus calls
either name or `_waitForHamletDefenseScore`. A script that did call it would
continue at once.

The hamlet score getters belong to `PlayerBase` and are described in the
[player and world native contracts](player-world-native-contract.md).
