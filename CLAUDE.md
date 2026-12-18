<!-- boards' KiCad rules, from anfroholic/boards' CLAUDE.md. The tools it names (tools/…) live in boards, the workshop. -->

# boards — Claude instructions

KiCad PCB projects, one folder per board (`<board>/cad_files/<board>.kicad_pcb`).

## PCB Routing Policy (KiCad)

Do NOT hand-route traces. Never write `(segment ...)`, `(arc ...)`, or `(via ...)`
entries into `.kicad_pcb` files with coordinates you computed yourself, and never
place tracks via the pcbnew Python API using self-chosen geometry. LLM-placed
routing produces clearance violations and poor paths. The one exception is
ground vias placed by `tools/gnd_via_place.py`, at ground pads and with
`--stitch` (see "Ground via at every ground pad" below). No other vias.

## Ground via at every ground pad (every board)

Every SMD pad on a ground net (any net whose name contains `GND`) needs a via on
the same net right next to it. Freerouting treats the pours as planes and never
adds these, so they must be planned for.

- **Via:** 0.6 mm pad / 0.3 mm drill, F.Cu to B.Cu, same net as the pad.
- **On a thermal spoke:** when the pad joins the pour through a thermal relief,
  the via sits on one of the relief's spokes, not just near the pad. That means
  the via centre is within half a spoke width of the spoke's centre line. The
  via's copper edge is no further from the pad edge than the thermal gap plus
  0.2 mm. On the ground zones here (0.3 mm gap, 0.4 mm spokes) that is 0.5 mm,
  so the spoke runs straight from the pad into the via. Spokes run from the pad
  centre along the pad's axes (or at the pad's spoke angle), so on a long pad
  the via goes at the middle of a side or at an end, not at a corner.
- **No spokes:** a pad with a solid zone connection needs the via's copper edge
  within 1.0 mm of the pad edge, or within 0.5 mm for 2-pad capacitors
  (refs `C*`).
- **Sharing:** adjacent ground pins of one part may share a via that passes
  for each pin.
- **Counts as a via:** plated through-hole pads on the same net, including THT
  pins and thermal vias inside a footprint.
- **Exceptions:** list them in `<board>/cad_files/gnd_via_ignore.txt` (`REF` or
  `REF:PAD`, one per line), with a `#` comment giving the reason. Examples: an RF
  ground copied from a vendor reference layout, or a pad under a shield can.

### When
1. **Placement:** leave room for a via beside every ground pad, and on the
   pad's side away from signal fan-out. Tight packing is fine, but not at the
   cost of these vias: if there's no room for one, say so during placement.
2. **Before routing:** run `python tools/gnd_via_place.py <board>.kicad_pcb`
   (KiCad's Python; `--dry-run` to preview). It places the vias on the spokes,
   checks clearance, and locks them so Freerouting routes around them. Re-running is
   safe. Exit code 1 lists pads with no legal spot: move parts, or flag them.
   Then run DRC once to confirm the new vias added no violations.
3. **After routing and a zone refill:** run `tools/gnd_via_place.py <board> --stitch`.
   Routing can cut a piece of ground pour off from the main ground. This mode
   finds such pieces and places one locked, clearance-checked via where each
   overlaps the main ground on the other layer. Then refill zones and re-run DRC.
4. **Check:** run with KiCad's Python:
   `python tools/gnd_via_check.py <board>.kicad_pcb` (exit code 1 = pads missing a via).
5. **Failures:** report every failing pad. Fix them by moving parts and
   re-routing, or flag them for a human to add in KiCad. Never hand-place a via
   to fix a failure.

## Ground pour reaches everywhere (every board)

The ground pour should reach every part of the board that can hold copper. A
pour can only pass between two pieces of other-net copper if the gap is at least
2 x zone clearance + zone minimum width. A narrower gap passes DRC but dams the
pour. A typical case is a via placed beside a track. Pour that is fenced in on
all sides becomes an island, and KiCad deletes it without a warning.

- **Zone settings:** ground zones use 0.2 mm clearance and 0.15 mm minimum
  width, so the pour passes any gap of 0.55 mm or more. `route_board.py` sets
  them; use `--keep-zones` to opt out.
- **Islands:** `gnd_via_place.py --stitch` also joins islands KiCad would
  delete. It places one via where an island overlaps main ground on the other
  layer, and skips islands under 1 mm^2.
- **Dams:** `tools/pour_check.py` lists each dam with the two copper items
  forming it, the gap and the area behind it.
  - A dam with a track or via on one side is *fixable*: `route_board.py`
    rips up just those nets, holds the gap open with a temporary keepout in the
    DSN, and re-routes. It keeps the result only if the pour improves.
  - A dam between two pads is a placement issue. Report it; don't try to route
    around it.
- **Check:** with KiCad's Python, run `python tools/pour_check.py <board>.kicad_pcb`.
  - It reports *reach*: the share of the area that could hold pour which the
    main ground actually covers, per layer.
  - Exit code 1 means some ground piece of 2 mm^2 or more is not joined to main
    ground.
  - `--svg map.svg` draws the result: main ground green, deleted islands red,
    dams circled.
- **Freerouting knobs** (`route_board.py` uses all of these):
  - typed DSN spacing (`wire_wire`, `wire_via`, `via_via`) set to the pour
    gap, with pad clearance unchanged;
  - `--router.neck_width_um` set to the board's minimum track width (the default
    neck-down produces track_width DRC errors);
  - `--router.scoring.via_costs`.
  - Do not add an `(autoroute_settings ...)` block to the DSN. Freerouting 2.5
    then silently stops loading the design and routes nothing. Per-layer trace
    costs go in a separate rules file passed with `-dr` instead (`route_board.py`
    variants with `layer_costs`). Other settings go on the command line as
    `--router.<section>.<key>=value`; unknown keys only log a warning.

### Your job (do these)
- Verify the netlist/schematic is consistent with the board (no missing or
  orphaned nets, footprints match symbols). `kicad-cli pcb drc --schematic-parity`
  covers this.
- Handle component placement intent when asked (grouping, orientation,
  keepouts, connector/edge constraints).
- Set up net classes (track width, clearance, via size) and design rules
  before routing.
- Define keepout/rule areas and zones as needed.

### Preflight: find the toolchain (every routing session)
This repo moves between machines. Do not assume install paths; locate each tool
fresh and stop if any check fails.

1. **KiCad**: `kicad-cli` and KiCad's bundled Python (on Windows, both live in
   `C:\Program Files\KiCad\<ver>\bin\`; use the highest `<ver>`).
   Confirm with `kicad-cli version`.
2. **pcbnew Python API**: using KiCad's Python, run
   `import pcbnew; print(pcbnew.Version(), hasattr(pcbnew,'ExportSpecctraDSN'), hasattr(pcbnew,'ImportSpecctraSES'))`.
   Both must be `True`. (Verified on KiCad 10.0.3. If a future KiCad drops the
   SWIG API, stop and ask; do not improvise a replacement.)
3. **Java 21+**: required by Freerouting 2.x. Check `java -version`. If it's not
   on PATH, check bundled runtimes, but only use one that is 21 or newer.
4. **freerouting.jar**: look in a `tools/` folder, the Freerouting KiCad plugin
   (`Documents/KiCad/<ver>/3rdparty/plugins/app_freerouting_kicad-plugin/jar/`),
   or ask the user where it is.

If anything is missing or too old, **stop and ask the user to install or upgrade it**.
Name exactly what is needed, for example "Install a Java 21+ JDK (e.g. Eclipse Temurin 21)",
"Install Freerouting 2.x (via the KiCad Plugin & Content Manager or the GitHub release jar)",
or "Upgrade KiCad to 9+". Do not work around it.

### Routing (delegate to Freerouting)
`tools/route_board.py` runs every step below on one board, in place:

    python tools/route_board.py <board>.kicad_pcb --from-scratch [--libs DIR]

Run it with KiCad's Python, on a copy if you want to compare. It also does:
- the preflight and the ground-zone settings;
- several routing variants in parallel, keeping the best by unrouted count,
  DRC, and pour reach and dams (`--tries`, default 4). Freerouting is not
  deterministic, so if no variant is fully routed and DRC clean, it runs
  another batch (`--batches`, default 2);
- the stitch step, removal of dangling via/track stubs the router leaves, and
  the pour repair (`--repair-rounds`, default 4): it re-routes only the nets that
  fence in lost pour or form fixable dams, and keeps a trial only if nothing
  gets worse;
- ERC, the ground-via check and the pour check, then prints a summary.

Exit code 0 means everything is clean. `--libs DIR` points KiCad at stock
`footprints/`, `symbols/` and `3dmodels/` folders for that run only. Use it on a
machine without KiCad's libraries installed; otherwise DRC and ERC report every
stock part as "library not found".

0. Place ground-pad vias with `tools/gnd_via_place.py` (see above). When
   re-routing from scratch, keep the existing GND stitching vias and lock them,
   so the DSN marks them fixed instead of letting Freerouting rip them up.
1. Export the board to Specctra DSN (KiCad's Python):
   `pcbnew.ExportSpecctraDSN(board, "board.dsn")`
2. Run Freerouting headless:
   `java -jar freerouting.jar -de board.dsn -do board.ses -mp 20`
   (`-mp` = max passes; increase for dense boards)
3. Import the result:
   `pcbnew.ImportSpecctraSES(board, "board.ses")`, then `board.Save(path)`.
4. Refill zones and run DRC:
   `kicad-cli pcb drc --refill-zones --save-board --schematic-parity --exit-code-violations -o board-drc.rpt board.kicad_pcb`
5. Stitch cut-off ground pour and islands: `python tools/gnd_via_place.py board.kicad_pcb --stitch`.
   If it placed vias, repeat step 4.
6. Run the ground-via check: `python tools/gnd_via_check.py board.kicad_pcb`
   and the pour check: `python tools/pour_check.py board.kicad_pcb` (both with
   KiCad's Python).
7. Report DRC results, unrouted nets, ground-via failures, pour reach, and
   lost pieces and dams. Do NOT manually patch failures with
   hand-placed segments. Instead adjust rules, net classes, placement, or
   Freerouting parameters and re-run, or flag the issue for a human to fix with
   KiCad's interactive (push-and-shove) router.

Close the board in the KiCad GUI before scripting against it. If a
`~<board>.kicad_pcb.lck` file is present, ask first.

### If Freerouting is unavailable
Stop and say so. Do not fall back to hand-routing or writing an ad-hoc
routing script unless explicitly told to.

### Always
- Keep `.dsn`, `.ses`, and DRC reports out of version control (already covered
  by `.gitignore`) unless asked otherwise.
- Summarize: nets routed / unrouted, DRC violation count, ground pads missing a
  via (from `tools/gnd_via_check.py`), pour reach and dams (from
  `tools/pour_check.py`), and any rule changes made.
- When several boards are requested, route them in parallel (one subagent per
  board), each following this policy.
