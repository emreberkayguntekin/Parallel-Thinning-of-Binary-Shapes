## Prompt 0 — Context and rules (send first)

```text
You are a computer vision and Python engineering assistant. Help us build a clean, reproducible,
presentation-ready Jupyter Notebook for our university course "Fundamentals of Image Processing" (INF605,
Türk-Alman Üniversitesi). Topic: **Parallel Thinning of Binary Shapes**, based on
T. Y. Zhang & C. Y. Suen, "A fast parallel algorithm for thinning digital patterns", Commun. ACM 27(3), 1984.

### Goal of the notebook
1. Implement Zhang–Suen from scratch, step by step.
2. Reproduce results from the paper as closely as possible.
3. Design our OWN improved variant, "TG-ZS (Topology-Guarded Zhang–Suen)".
4. Stress-test TG-ZS first, then run Zhang–Suen and TG-ZS on the SAME real datasets and compare them.
5. Compare with the library function `skimage.morphology.skeletonize`.
The notebook will be shown in a live demo, so keep it simple: few, well-explained cells, no clutter,
no teammate guide, no synthetic dataset generator.

### Language & style
- All code, comments, docstrings and Markdown in English.
- Short Markdown cells before each code cell that explain the idea (use LaTeX for formulas).
- Clean, modular, vectorized NumPy code; short comments on what each block does.
- The notebook must run from top to bottom without errors and must also work offline after the first run.

### Library rule (strict)
- Allowed: NumPy, SciPy (resizing, connected-component labeling, distance transform, uniform filter),
  Matplotlib, pandas (tables), Pillow (image I/O), urllib/gzip (downloads).
- Every thinning step (Zhang–Suen, Hit-or-Miss, staircase cleanup, pruning, Otsu threshold) is our own code.
- `skimage.morphology.skeletonize` may be imported ONLY in the comparison sections (8 and 9).
  `skimage.data.page()` may be used only to read a sample image.

### Plot style (one style for the whole notebook)
- Fixed method colors: Zhang–Suen = #257de0 (blue), TG-ZS (ours) = #f47230 (orange),
  scikit-image = #00b894 (green). Light gray grid (#e4e4e4), no top/right spines, left-aligned titles.
- Every chart title says the direction: "↑ higher = better" or "↓ lower = better".
- Never a dual y-axis; never truncated bar charts — use dot/dumbbell plots when the axis does not start at 0.
- Helper functions: `overlay(binary, skeleton)` (gray shape, red skeleton) and `show(axis, image, title)`.

Do not write code yet; confirm the plan in 5 bullet points. Then wait for Part 1.
```

---

## Prompt 1 — Overview, environment and data (Sections 0–2)

```text
Build Part 1 of the notebook.

1. Title & summary Markdown cell:
   - Title "Parallel Thinning of Binary Shapes", subtitle "Zhang–Suen (1984) from scratch, our own
     extension TG-ZS, and a benchmark on real data"; course, team names and a placeholder for the GitHub link.
   - "What we did" table (step / content / section) with the 7 steps listed in Prompt 0.
   - Datasets sentence, a 10-item Roadmap, and a quote block with the library rule.

2. Section 1 — Environment check: all imports, print versions of Python, NumPy, SciPy, Matplotlib, pandas,
   Pillow; RANDOM_SEED = 605; EIGHT = np.ones((3,3), bool); the rcParams style, the COLORS dict and the
   `overlay` / `show` helpers. Also add a `dot_plot(axis, categories, series, title, log=False)` helper:
   one row per category, one marker per series (o, s, ^), a thick light-gray line between min and max,
   value labels when there is only one series, axis padding instead of a zero baseline.

3. Section 2.1 — Datasets. Markdown table + a `DATASETS` dictionary. Each entry has title, source
   ("github", "kagglehub" or "local"), folder, scale, threshold ("otsu" or "adaptive"), window/offset for
   adaptive, dark_ink:
   - shapes: "Binary shapes (MPEG-7)", scale 0.5, otsu, dark_ink False
   - mnist: "Handwritten digits (MNIST)", scale 4, otsu, dark_ink False
   - iam: "Scanned handwriting (IAM)", scale 1, otsu, dark_ink True
   - hcl2000: "Chinese handwriting (HCL2000)", scale 2, otsu, dark_ink True
   - oracle: "Noisy scans (Oracle-MNIST)", scale 4, adaptive window 41 offset 25, dark_ink False
   - page_scan: "Noisy OCR page (scan)", scale 2, adaptive window 31 offset 10, dark_ink True
   - fingerprint: SOCOFing via kagglehub ("ruizgara/socofing/versions/2", subfolder "SOCOFing/Real",
     limit 6, crop (2,4,2,4), scale 2, adaptive 17/10, dark_ink True) — enabled=False by default (811 MB)
   - own: "Our own images", source "local", folder data/own, otsu, dark_ink True

4. Download cell: `download_samples()` runs only if the folders are missing and saves every sample as PNG in
   ./data (about 3 MB), with try/except and a clear warning when offline. Sources (raw.githubusercontent.com):
   - MPEG-7: opencv/opencv_extra/4.x/testdata/cv/shape/mpeg_test/{name}.png — classes apple, children,
     device7, Heart, teddy; images 1 and 11 of each.
   - MNIST test set: fgnt/mnist/master/t10k-images-idx3-ubyte.gz — 8 random images (seeded).
   - Oracle-MNIST test set: wm-bupt/oracle-mnist/main/data/oracle/t10k-images-idx3-ubyte.gz — 8 random images.
   - IAM page r06-137: githubharald/WordDetector/master/data/page/r06-137.png — crop 3 text lines
     (rows 20–200, 560–740, 1110–1290, columns 20–1950) at half resolution.
   - HCL2000: JackElsey/chinese-handwriting-compilation/master/output/{char}.png for 永我中国学龙书好;
     each sheet is a 4×4 grid, take one random cell; save as hcl_<pinyin>.png.
   - Scanned printed page: skimage.data.page(), split into left and right halves.
   Write `read_idx_images()` for the gzipped IDX format yourself.

5. Section 2.2 — Binarization from scratch: Otsu (maximize between-class variance, show the formula in
   Markdown) and adaptive local-mean thresholding with ndimage.uniform_filter. `prepare()` crops and resizes
   (cubic when enlarging); a `Sample` dataclass (dataset, name, gray, binary); load all datasets, skip
   missing ones with a message, and print one summary line per dataset (count, size, foreground %).

6. Section 2.3 — Visual check: one row per dataset, 4 columns = (gray, binary) for two samples; dataset
   title written vertically on the left; crop very wide IAM lines to the first 330 columns for display.
```

---

## Prompt 2 — Zhang–Suen and the paper reproduction (Sections 3–4)

```text
Build Part 2 of the notebook.

1. Section 3.1 — Neighborhood: Markdown with the 3×3 table (P9 P2 P3 / P8 P1 P4 / P7 P6 P5), the meaning
   of B(P1) and A(P1), and the vectorization idea (shift the padded image once per neighbor).
   Code: `get_neighbors(padded)` returning [P2..P9] clockwise from north, `count_B`, `count_A`, and a worked
   example on one 3×3 window where A = 2 (a bridge pixel that must stay).

2. Section 3.2 — Sub-iterations: Markdown table with the extra conditions
   (sub-it. 1: P2·P4·P6 = 0 and P4·P6·P8 = 0; sub-it. 2: P2·P4·P8 = 0 and P2·P6·P8 = 0).
   Code:
   - `mark_zhang_suen(padded, sub_iteration, b_min=2)` — mark on the frozen image.
   - `ThinningResult` dataclass: skeleton, time_ms, deleted (one [sub1, sub2] row per iteration),
     snapshots, and an `iterations` property.
   - `run_zhang_suen_loop(binary, b_min=2, guard=None, max_iter=None, keep_snapshots=False)`: pad once,
     work on a view, mark → optional guard(image, marked) → delete all together; stop after an iteration
     that deletes nothing. `b_min` and `guard` are hooks for our own method later.
   - `zhang_suen(binary, **kwargs)` = the original algorithm (b_min=2, guard=None).

3. Section 3.3 — Peeling a digit: on the first MNIST sample, a figure with a grouped bar chart of deleted
   pixels per sub-iteration (left) and 5 overlay snapshots (input → final). Print iterations, pixel counts, ms.

4. Section 4.1 — Thick capital H (40×36, two 8-px strokes rows 4–36, crossbar rows 16–24). Show every
   iteration with the just-deleted pixels in yellow. Write `count_objects_holes` (8-connected objects,
   4-connected background holes) and `endpoints`. Print pixel reduction and PASS/FAIL for: one connected
   piece, crossbar connects both strokes, exactly 4 end points, no 2×2 block.

5. Section 4.2 — Speed claim of Table I (paper: 1.5×–2.3× faster than multi-pass methods). Implement the
   Gonzalez & Woods sequential Hit-or-Miss thinning with 8 rotated structuring elements
   (B1 = [[0,0,0],[X,1,X],[1,1,1]], B2 = [[X,0,0],[1,1,0],[1,1,X]], X = don't care, rotations of 90°).
   For every image: best-of-3 time of both methods and the number of passes (2·iterations vs 8·iterations).
   Two horizontal bar charts per dataset: median speed-up (with the paper's 1.5–2.3 range shaded, legend
   below the chart) and mean passes. Then a short Markdown "Result" note: same direction as the paper,
   but our baseline is different, so the exact factor is not expected to match.
```

---

## Prompt 3 — Our method TG-ZS (Section 5)

```text
Build Part 3: our own method, TG-ZS (Topology-Guarded Zhang–Suen).

1. Section 5.1 Markdown: a table of four Zhang–Suen weaknesses and our fixes:
   - W1: 2-px diagonal lines are eaten from both ends → Lü–Wang condition 3 ≤ B(P1) ≤ 6 [Lü & Wang 1986].
   - W2: small objects (2×2 dot) vanish → component guard (ours): if a pass would delete every pixel of an
     8-connected component, keep one pixel.
   - W3: staircase pixels remain → m-connectivity cleanup with 4 rotated hit-or-miss corner masks.
   - W4: boundary noise creates short spurs → scale-aware pruning (ours): delete an end branch if it is
     shorter than α·r(J), where r(J) is the distance-transform value at the junction J it grows from.
   Explain why "scale-aware" (a fixed length fails for thin vs. thick strokes). Only parameter: α (default 1.0).

2. Code:
   - `component_guard(image, marked)` with ndimage.label + np.bincount (vectorized, no per-pixel loops).
   - `remove_staircases(skeleton)` with CORNER = [[X,1,X],[0,1,1],[0,0,X]] and its 4 rotations, repeated
     until nothing changes.
   - `prune_spurs(skeleton, radius, alpha)`: walk from every end point along the 1-px path until a junction
     (≥ 3 neighbors), another end point (isolated stroke → keep) or the length limit; delete the path if
     its length < α·radius[junction].
   - `tg_zs(binary, alpha=1.0, lu_wang=True, guard=True, strict=True, return_result=False)`:
     Zhang–Suen loop with b_min=3 and the guard → staircase cleanup → pruning → one more Zhang–Suen loop
     (pruning can leave a 1-px bump) → staircase cleanup. The switches allow an ablation later.
     It must be idempotent: tg_zs(tg_zs(x)) == tg_zs(x).
   - `METHODS = {"Zhang–Suen": ..., "TG-ZS (ours)": ...}`.

3. Section 5.2 — First look: for 4 real images (oracle, hcl2000, mnist, page_scan) show ZS overlay,
   TG-ZS overlay and a difference map (white = both, blue = ZS only, orange = TG-ZS only).
```

---

## Prompt 4 — Stress tests and parameter effects (Sections 6–7)

```text
Build Part 4.

1. Section 6 — Stress tests with automatic PASS/FAIL, run for Zhang–Suen and TG-ZS. Small test patterns are
   allowed only here: 2×2 dot, 2-px 45° diagonal, the H from Section 4, a ring, a Y. Tests:
   2×2 dot survives · 2-px diagonal keeps its length (row span ≥ 12) · H: 1 piece and 4 end points ·
   ring keeps its hole · Y has exactly 3 end points · strictly 1 px on ring, H, Y (no redundant pixels) ·
   idempotent on 3 HCL characters · topology preserved on all real noisy scans (oracle + page_scan) ·
   topology preserved under rotation 0–330° in 30° steps · topology with 3% salt & pepper noise.
   `redundant_pixels` = pixels removed by the staircase cleanup + full 2×2 blocks.
   Show a green/red pass-fail matrix ("✓ pass" / "✗ fail", score per method in the title) and a 2×5 grid
   of the small patterns for both methods (pixels, objects, holes in the titles).

2. Section 6.1 — Noise robustness on HCL2000: flip 0, 1, 2, 4, 6, 8 % of the pixels, 3 seeds. Two line
   charts: topology preserved (%) and short spurs per character. Write `stroke_width` (2 × median distance
   transform on the skeleton) and `count_spurs(skeleton, length)` (peel end points `length` times, regrow
   long branches with conditional dilation, count the removed branches).

3. Section 7.1 — Pruning strength α ∈ {0, 0.5, 1, 1.5, 2, 3} on all datasets. Shape fidelity =
   IoU between the input and the union of discs rebuilt from the skeleton (radius = distance transform).
   Two separate line charts (spurs, fidelity), one line per dataset, dashed line at the default α = 1,
   shared legend below. Then a 2×4 visual for the oracle image and the MPEG-7 shape where pruning changes
   the most end points (α = 0, 1, 2, 3; end points and fidelity in the titles).

4. Section 7.2 — Ablation: switch on W1 → W2 → W3 → W4 one after another over all images; print the table
   and draw 4 dot plots (topology %, strictly 1-px %, spurs, fidelity).
```

---

## Prompt 5 — Benchmark, skimage comparison, conclusions (Sections 8–10)

```text
Build Part 5, the final part.

1. Section 8 — Benchmark on every image of every dataset: Zhang–Suen, TG-ZS and (reference only)
   `skimage.morphology.skeletonize`, imported here with a comment. Markdown metric table:
   topology preserved (%) ↑, strictly 1 px (%) ↑, short spurs per image ↓, shape fidelity IoU (%) ↑,
   runtime (median of 3 runs, ms) ↓. Explain that there is no ground-truth skeleton, so the metrics must be
   read together. Warm up skimage before timing. Store every skeleton for later figures.
   - 8.1 Scoreboard heatmap (method × metric), each column colored on its own (green = best, red = worst,
     direction taken into account), values written in the cells.
   - 8.2 Per dataset: 4 dot plots side by side (one per metric), one marker per method, shared legend below.
   - 8.3 Runtime vs. foreground pixels: log–log scatter, one marker shape per method.
   - 8.4 Gallery: one image per dataset — gray input, ZS overlay, TG-ZS overlay, difference map.

2. Section 9 — Comparison with skimage: Markdown on the lookup-table approach. Agreement F1 with 1-px
   tolerance (precision/recall via binary dilation) for both of our methods vs. skimage; dot plot of F1 per
   dataset and a dot plot of median runtime on a log axis. Print the mean agreement of our Zhang–Suen.
   Markdown note: remaining differences are single pixels; the library removes some staircase pixels and
   protects some small structures (problems that TG-ZS also addresses); it is faster because it is compiled.

3. Section 10 — Conclusions: a code cell that prints the averages of both methods for every metric and the
   stress-test scores; then Markdown bullets: Zhang–Suen works; where it fails; what TG-ZS fixes and its
   price (runtime); the α trade-off; honest limits (heavy salt & pepper noise creates many spurs for both,
   denoising must happen before thinning; our stress tests were designed around our four fixes).

4. References: Zhang & Suen 1984; Lü & Wang 1986; Gonzalez & Woods 2018; Lam, Lee & Suen 1992;
   Guo & Hall 1989; the data sources (MPEG-7, MNIST, IAM, HCL2000, Oracle-MNIST, skimage page, SOCOFing)
   with a note to check licenses before making the repository public.

5. A `requirements.txt` block: numpy>=1.26, scipy>=1.11, matplotlib>=3.8, pandas>=2.0, pillow>=10.0,
   scikit-image>=0.22 (comparison + sample page), jupyter>=1.0, kagglehub>=0.3 (optional, fingerprints only).
```
