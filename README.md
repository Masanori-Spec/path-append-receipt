# PathAppendReceipt v1.0

[配布ZIPをダウンロード](./PathAppendReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration and regression receipts for Java2D **Path2D.Double.append**. A drawing pipeline can silently change a subpath boundary, a closing edge or the fill rule while retaining the same endpoint. Compare actual JVM geometry and a separate immutable-subpath/left-ray oracle before selecting the smallest explicitly permitted policy edit.

**Minimal example:** an open path M(0,0) L(4,0) L(0,0) followed by a connected source M(0,0) L(0,4) omits the equal-endpoint joining line. Add CLOSE before appending and the explicit CLOSE followed by L(0,0) survives, although the current point is the same. With nested same-direction rectangles, a source's even-odd rule does not turn a non-zero destination into an even-odd path. Changing the destination rule does. Run `tests/AppendRepro.java` for the observed segments and center fill.

## Run offline

Linux OpenJDK 21.0.13.1 source-file launcher, Python 3.12 standard library, headless. Fixed small synthetic integer-coordinate fixtures only. No external package, imported drawing, real data, renderer, network or service. Other platforms/JVM versions yield HOLD.

From the extracted root, use fresh output paths:

```sh
python3 -B path_append.py plan examples/01-equal-endpoint-connect-preserves-subpath.json --out receipt.json --export replay
python3 -B path_append.py check examples/01-equal-endpoint-connect-preserves-subpath.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir observed
```

The export includes its own probe Java source and Python runner, exact selected recipe, native trace, selected observations and per-fixture evidence. No original checkout is needed. `Main.final` is UTF-8/ASCII canonical JSON of the selected segment-state observation, not a drawing or serializable Java object. `Main.evidence.json` contains the full last-stage evidence. Receipt exit codes: 0 (match/repair), 3 (HOLD), 2 (invalid input). Check re-runs the finite search and compares the complete receipt. All artifacts use fresh paths and refuse overwriting.

## Contract

JSON version 1 has steps, fixtures, views. Steps contain old and choices; choices[0] is the candidate, remaining choices are explicitly allowed replacements. 1–8 steps, 1–5 distinct choices per site, 1–4 fixtures, 1–60 views, at least one hard view. A fixture has initial (0–14) and rule (0 even-odd, 1 non-zero). View has id, fixture, stage (0 = initial), metric, target (old/candidate/soft); old and candidate preserve a hard reference value, soft counts toward collateral changes. CLI --cap 1–10000 bounds evaluated candidate combinations. Search minimizes changed sites, then changed view values, then choice-index vector lexicographically; completes all combinations at the first feasible edit depth. No implicit changes, no global optimality claim beyond candidate lists.

Each policy is {"op":"append","args":[3,1,1,0,0,0]} or a similarly bounded operation:

- append [source ID, source winding rule, connect, API, dx, dy]: 0/1 connect and API; API 0 calls append(Shape, bool), translation must be zero; API 1 calls append(PathIterator, bool), integer translation -2..2 per axis. Source is separately constructed and reset after append to exercise copy independence.
- move/line [x,y], quad [cx,cy,x,y], cubic [cx1,cy1,cx2,cy2,x,y] with integer coordinate -8..8.
- close, reset, noop take no arguments. rule [r] allows -1,0,1,2 for explicit invalid-rule testing.
- Empty-path line/quad/cubic/close and invalid rule are recorded as known native exceptions, not omitted. Intentional exception observations can be retained by a contract.

Fixture/source IDs (also defined in code): 0 empty; 1 move-only; 2 open horizontal; 3 open vertical starting at previous endpoint; 4 closed triangle; 5 triangle with explicit return line; 6 quadratic; 7 cubic; 8 two subpaths; 9 nested same-direction rectangles; 10 move and close; 11 post-close line; 12 trailing move; 13 negative coordinates; 14 closed cubic.

## Observations and limits

- Native iterator segment order/type/coordinates (0 move,1 line,2 quad,3 cubic,4 close), native current point, destination and source winding, source iterator before append and post-reset target state.
- Native integer bounds and 64 point-containment probes **only for paths without quadratics/cubics**. Probe coordinates are fixed x+1/101, y+1/103, with x,y in {-2,0,1,2,3,4,5,6}; for this bounded integer geometry these lie off line boundaries. Fill ray oracle implicitly closes open subpaths. Curve bounds and contains are null; a hard view directly requesting unsupported contains/bounds/fill_probe_count returns HOLD_SCOPE. Control hull includes control points, is not a tight curve bound. No curve interior, rasterization, strokes, tolerance or arbitrary transforms guaranteed.
- Derived segment counts, tail_closed, start points, control hull, append_effect and origins. Origins are model labels [step, source-segment ordinal, role] verified against the resulting native segment sequence; they are not native metadata. bridge records insertion (including zero-length after CLOSE); omit_equal_join only for an open matching endpoint. Trailing move replacement and duplicate-close omission are version-observed. Earlier subpath CLOSE and later line are distinct.
- canonical_state and output_hex describe only the declared observation projection, not full graphical equivalence. fill_probe_count counts true probes, null for curves. Unknown model/native mismatch and unsupported runtime return HOLD, no export; no claiming that finite probe equality proves identical filled regions.

Examples include empty destination/source, open matching vs unequal endpoints, CLOSE versus manual return, multiple subpaths, curves, translated iterator, source-rule difference, invalid operations, two fixtures and infeasible cases. See README.ja.md and VALIDATION.md.

## Sources and distinction

- [Java SE 21 Path2D](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/Path2D.html): append/connect, destination winding, close/current state.
- [Java SE 21 Path2D.Double](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/Path2D.Double.html): double-precision segment model.
- [Java SE 21 PathIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/PathIterator.html): segment types, closure and fill rules.

The JDK API provides individual operations; this tool provides a reproducible, bounded migration comparison and repair receipt, not a replacement geometry library. ContourLock concerns contour orientation/fill conversion, BezierFlatnessReceipt concerns curve flattening and error bounds, PolygonCacheReceipt concerns cached bounds after array edits, and PathLengthBerth concerns SVG dash-distance calibration. This project concerns append topology, subpath history and destination rule ownership. No claim of unique implementation or market demand. MIT.
