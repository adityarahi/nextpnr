# Faster router2 on ECP5: results so far

**Status, 2026-12-25.** Four changes to nextpnr's router2 and timing analyser, on branch
[`router-perf`](https://github.com/adityarahi/nextpnr/tree/router-perf) of `adityarahi/nextpnr`.

## Summary

- On six VexRiscv designs on ECP5, router2 now takes **35–41% less time** than upstream nextpnr (1.55–1.71x faster).
  It was faster in all 36 measured pairs.
- **The routing results are bit-identical:** same routing checksum, wire count and Fmax, and byte-identical timing
  reports, in every one of the 36 pairs. None of the changes alters what the router does; they only make it cheaper.
- Total CPU time also went down (for example 108 s → 87 s on the largest design), so the gain does not come from
  burning more cores.
- Peak memory is within ±90 MB of upstream (−90 MB to +22 MB).

## Baseline vs all changes

Baseline is upstream nextpnr at
[`0989c9d4`](https://github.com/adityarahi/nextpnr/commit/0989c9d4). "All changes" is
[`c80d922b`](https://github.com/adityarahi/nextpnr/commit/c80d922b), which contains all four changes listed below.
Each value is the mean of 6 runs (3 placements × 2 repeats), with baseline and final runs interleaved.

| Design | Device | Logic used | Router iterations | Router time, baseline | Router time, all changes | Change | Speed-up |
|---|---|---|---|---|---|---|---|
| S (1 small core) | LFE5U-85F | 3% | 7–8 | 3.59 s | 2.14 s | −40.3% | 1.67x |
| M (1 Linux-capable core) | LFE5U-85F | 6% | 18–20 | 6.45 s | 4.17 s | −35.4% | 1.55x |
| L (2-core SMP cluster) | LFE5U-85F | 27% | 11–14 | 18.25 s | 11.01 s | −39.7% | 1.66x |
| XL (4-core SMP cluster) | LFE5U-85F | 49% | 11–18 | 38.20 s | 23.04 s | −39.7% | 1.66x |
| M7 (7 × M) | LFE5U-45F | 79% | 19–24 | 30.24 s | 19.12 s | −36.8% | 1.58x |
| L3 (3 × L, 6 cores) | LFE5U-85F | 75% | 13–21 | 57.62 s | 33.76 s | −41.4% | 1.71x |

"Logic used" is the share of the device's LUT/carry slots (TRELLIS_COMB). "Router time" is the `Router2 time`
that nextpnr logs; it covers router2's setup and all its iterations.

The same runs, other measurements:

| Design | Whole run (wall), baseline → all changes | CPU time | Instructions | Cycles | Peak memory | Results identical |
|---|---|---|---|---|---|---|
| S | 4.16 → 2.67 s (−36%) | 4.8 → 3.6 s | −13% | −27% | 662 → 585 MB | 6/6 |
| M | 7.30 → 4.96 s (−32%) | 8.8 → 7.6 s | −13% | −21% | 708 → 618 MB | 6/6 |
| L | 21.30 → 14.05 s (−34%) | 31.0 → 25.4 s | −17% | −24% | 1,039 → 992 MB | 6/6 |
| XL | 43.90 → 28.75 s (−35%) | 66.0 → 53.1 s | −16% | −26% | 1,402 → 1,383 MB | 6/6 |
| M7 | 34.66 → 23.36 s (−33%) | 62.5 → 53.4 s | −13% | −21% | 955 → 967 MB | 6/6 |
| L3 | 66.70 → 42.57 s (−36%) | 107.5 → 86.8 s | −16% | −26% | 1,787 → 1,809 MB | 6/6 |

"Whole run" is the full nextpnr process for routing a saved placement: it also includes loading the design and
writing reports. "Results identical" counts pairs with the same routing checksum, wire count, Fmax and timing report.

## The four changes

| # | Commit | What it changes | Router time change (vs the previous step) |
|---|---|---|---|
| 1 | [`777feb56`](https://github.com/adityarahi/nextpnr/commit/777feb56) | Flat wire index on ECP5 | −24% to −37% |
| 2 | [`d9e38811`](https://github.com/adityarahi/nextpnr/commit/d9e38811) | Parallel timing-analysis loops (oneTBB) | −3% to −7% on XL, M7, L3; within noise on S, M, L |
| 3 | [`49f0fef9`](https://github.com/adityarahi/nextpnr/commit/49f0fef9) | Timing graph walked through precomputed arrays | −2% to −14% |
| 4 | [`c80d922b`](https://github.com/adityarahi/nextpnr/commit/c80d922b) | Skip unaffected nets in repeated wire-reservation passes | −3% to −10% |

Per-design detail (mean router time change; each step was measured against the step before it, interleaved, on its
own day):

| Step | S | M | L | XL | M7 | L3 |
|---|---|---|---|---|---|---|
| 1 Flat wire index | −36.3% | −31.2% | −27.7% | −36.5% | −23.9% | −32.2% |
| 2 TBB timing loops | −1.2% | −5.6% | +3.0% | −2.7% | −3.0% | −6.5% |
| 3 Precomputed timing-graph arrays | −2.6% | −4.0% | −1.9% | −8.7% | −14.4% | −11.3% |
| 4 Reservation skip | −5.4% | −4.6% | −7.0% | −8.3% | −3.4% | −9.8% |

Step 2's values for S, M and L are within run-to-run noise (2–3 pairs each).

### 1. Flat wire index on ECP5 (`common/route/router2.cc`)

router2 keeps its own data for every routing wire in an array, and maps each wire to its slot. On ECP5 that mapping
was a hash-table lookup (`dict<WireId, int>`), done for every wire the search touches: 24% of router time. Himbaechel
architectures already used a flat table (tile offset + wire number within the tile). ECP5 now uses the same scheme.

### 2. Parallel timing-analysis loops (`common/kernel/timing.cc`, CMake option `USE_TBB`)

After every routing iteration the timing analyser recomputes all arrival times, required times, slacks and
criticalities. Three of its per-port loops (reset, slack and criticality) now run with `tbb::parallel_for`. Each
port appears once in the topological order and writes only its own data, so this is race-free. The worst slack per
clock domain is reduced per thread and merged with `min`, so the result does not depend on thread scheduling.

`USE_TBB` is **off by default**. Without it, the loops run serially exactly as before. The results above use
`USE_TBB=ON` (oneTBB 2022.3).

### 3. Timing graph walked through precomputed arrays (`common/kernel/timing.cc`)

The forward and backward timing walks looked up every port, net and cell by name, for every edge, on every run. The
graph is now flattened once, when the analyser is set up: one pointer per port in topological order, and per-port
lists of neighbours. The walks visit neighbours in the same order as before, so all values, and the worst-path
pointers used for critical-path reports, are unchanged. On the largest design the two walks went from 11.6 s to
4.2 s in total. Instructions hardly changed; the gain is fewer cache misses.

This change also applies to the placer, which uses the same timing analyser. Placements made with it are
byte-identical to those made by the previous step's build (checked on S and M).

### 4. Skip unaffected nets in repeated wire-reservation passes (`common/route/router2.cc`)

Before routing, `find_all_reserved_wires` reserves wires that a net is forced to use. Because one net's reservations
can limit another's, it repeats full passes over all nets until a pass changes nothing. On the largest design that
was 3 passes of about 2.6 s each, but the 2nd pass changed only 24 nets and the 3rd none.

Each net's run now records the free wires its searches found a way through. In later passes a net is re-run only if
one of those wires has since been reserved by another net. Any other net would make exactly the same decisions, for
three reasons:
- reservations never change once made;
- a wire reserved for the net itself is treated like a free one;
- a wire found to be a dead end stays a dead end when someone else reserves it.

On the largest design this step went from 7.7 s to 2.9 s (the 2nd pass re-runs 969 nets instead of 94,534), using
21 MB of extra memory. The full reservation table after this step was checked to be identical to the previous
build's on all 18 test cases.

## How we checked that results did not change

- **Routing checksum** (`Checksum:` in nextpnr's log), wire count and Fmax: identical in every pair, at every step.
  Route-only runs are deterministic, so repeats of the same binary also give identical checksums.
- **Timing reports** (`--report` JSON, with Fmax and critical paths): byte-identical in every pair.
- **Step 3:** placements made with the new code are byte-identical to the previous build's (S and M).
- **Step 4:** a hash of router2's full reservation table after the reservation step is identical to the previous
  build's on all 18 design/placement cases.
- **Parallel code (step 2):** every parallel loop writes only data owned by its own item. The one shared result
  (worst slack per clock domain) is merged with `min`. nextpnr's hash tables can rehash during a lookup if they
  grew since the previous one; the code makes sure a serial lookup happens before any parallel reads.

## Method

- **Machine:** Intel Core i7-10750H (6 cores, 12 threads), 7.8 GB RAM for WSL2 on Windows. Linux 6.6 (WSL2).
- **Build:** GCC 15.2, `RelWithDebInfo`, `-DARCH=ecp5 -DUSE_TBB=ON`, oneTBB 2022.3. Designs synthesised with
  Yosys 0.72.
- **Designs:** VexRiscv cores from the VexRiscv repository's pre-generated Verilog (`VexRiscv_Lite`,
  `VexRiscv_Linux`, and the `VexRiscvLitexSmpCluster` 2- and 4-core configurations). A generated wrapper connects
  the cores' many I/O ports through a shift register, so the design fits the package's pins. The larger designs are
  several copies of the same core.
- **Fixed placements:** every design was placed once per seed (seeds 1–3) with the upstream binary and saved.
  Both binaries then route the same saved placement (`--no-pack --no-place --router router2`). This keeps placement
  variation out of the router comparison.
- **Interleaving:** wall time on this machine can drift by tens of percent between sessions (one design took 52 s in
  one session and 78 s in another). So the two binaries are run
  alternately, design by design, and only compared within the same session. `perf stat` cycles and instructions are
  recorded alongside; instruction counts are deterministic.
- **Timing targets:** 50 MHz (S, M), 45 MHz (L, M7), 40 MHz (XL, L3). All runs met their targets.

### Limits of these results

- **Architecture:** ECP5 only. Steps 2–4 are in shared code and should help other architectures, but this has not
  been measured. On a Gowin GW5AST-138C (Himbaechel) test with one 20%-full design, a build with steps 1–2 was
  1.2% faster than upstream, with identical results; step 1 does not apply there.
- **Machine:** one laptop, under WSL2. Absolute times will differ on other machines.
- **Design family:** only VexRiscv-based designs.
- **Hard designs:** two of our denser designs (XL on LFE5U-45F at 94% logic, and 14 × M on LFE5U-85F at 80%) do
  not converge with upstream router2. The changes do not alter routing results, so they do not fix this either.
  These designs are not part of the speed set.

## What's next: where the time goes now

Profile of the final build (one run each, seed 1):

| | L3 | XL | M7 |
|---|---|---|---|
| Nets crossing the middle of the chip, routed on 1 thread | 30% of routing | 33% | 13% |
| Phases using only 2 threads (top/bottom, left/right halves) | 24% | 42% | 34% |
| Quadrant phase (4 threads) | 44% (3.1 of 4 threads busy on average) | 24% (3.6 busy) | 51% (3.3 busy) |
| All single-threaded work in the routing loop | 44% | 44% | 29% |

router2 splits the chip into fixed regions and uses at most 4 threads (`--threads` is ignored). Nets whose bounding
box crosses the middle of the chip are routed one at a time. Most of that time goes to a few hundred nets with 5 or
more sinks; no single net dominates. Routing more of these nets in parallel would change routing order and context,
so unlike the four changes above it would alter results. It would then be judged on routing quality (Fmax and wire
count), not on identical output.

## Reproducing

```sh
git clone -b router-perf https://github.com/adityarahi/nextpnr.git
cd nextpnr
cmake -B build -DARCH=ecp5 -DCMAKE_BUILD_TYPE=RelWithDebInfo -DUSE_TBB=ON   # needs Project Trellis and libtbb-dev
cmake --build build -j6
# route a saved placement:
./build/nextpnr-ecp5 --85k --package CABGA381 --lpf <pins.lpf> --json <placed.json> \
    --no-pack --no-place --router router2 --freq 40
```

ECP5's default router is router1, so `--router router2` is needed.
