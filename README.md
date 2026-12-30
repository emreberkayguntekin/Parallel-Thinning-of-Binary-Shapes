<div align="center">

<h1>🦴 Parallel Thinning of Binary Shapes</h1>

<h3>Zhang–Suen (1984) &amp; <b>TG-ZS (Topology-Guarded Zhang–Suen)</b></h3>

<p><i>Peeling pixels layer by layer — without breaking a single bone.</i></p>

<p>
  <a href="https://github.com/emreberkayguntekin/Parallel-Thinning-of-Binary-Shapes">
    <img src="https://img.shields.io/badge/Course-INF605%20Image%20Processing-257de0?style=for-the-badge" alt="INF605 Image Processing">
  </a>
  <a href="https://github.com/emreberkayguntekin/Parallel-Thinning-of-Binary-Shapes">
    <img src="https://img.shields.io/badge/T%C3%BCrk--Alman%20%C3%9Cniversitesi-Group%209-f47230?style=for-the-badge" alt="Group 9">
  </a>
  <a href="src/all_in_one_extended.ipynb">
    <img src="https://img.shields.io/badge/Python-NumPy%20%C2%B7%20SciPy%20%C2%B7%20Pillow-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  </a>
  <a href="https://doi.org/10.1145/357994.358023">
    <img src="https://img.shields.io/badge/CACM%201984-Zhang%20%26%20Suen-00b894?style=for-the-badge" alt="Zhang & Suen 1984">
  </a>
</p>

<br>

<img src="assets/thinning_evolution_shape.gif" alt="Parallel Thinning in Action on MPEG-7 teddy-1" width="95%">

<p><i>Classic <b>Zhang–Suen (1984)</b> vs. our <b>TG-ZS</b> extension peeling <code>teddy-1.png</code> in real time — bright pixels are deleted on the current pass, the dark silhouette shows the original shape, and the right panel tracks their live difference map.</i></p>

</div>


# 🦴 Parallel Thinning of Binary Shapes

### Zhang–Suen (1984) & **TG-ZS (Topology-Guarded Zhang–Suen)**

*Peeling pixels layer by layer — without breaking a single bone.*

[[https://img.shields.io/badge/Course-INF605_Image_Processing-257de0?style=for-the-badge]](https://github.com/emreberkayguntekin/Parallel-Thinning-of-Binary-Shapes)
[[https://img.shields.io/badge/Türk--Alman_Üniversitesi-Group_9-f47230?style=for-the-badge]](https://github.com/emreberkayguntekin/Parallel-Thinning-of-Binary-Shapes)
[[https://img.shields.io/badge/Python-NumPy_·_SciPy_·_Pillow-3776AB?style=for-the-badge&logo=python&logoColor=white]](src/all_in_one_extended.ipynb)
[[https://img.shields.io/badge/CACM_1984-Zhang_%26_Suen-00b894?style=for-the-badge]](https://doi.org/10.1145/357994.358023)

<br>

<img src="assets/thinning_evolution_shape.gif" alt="Parallel Thinning in Action on MPEG-7 teddy-1" width="95%">

*Classic **Zhang–Suen (1984)** vs. our **TG-ZS** extension peeling `teddy-1.png` in real time — bright pixels are deleted on the current pass, the dark silhouette shows the original shape, and the right panel tracks their live difference map.*

</div>

---

## 🎯 Why This Project Exists

Ever tried shrinking a bold marker drawing down to a clean, **1-pixel-wide stick figure** without turning an **H** into two sad vertical bars `| |` or accidentally deleting the dot on an **i**?

That is the core puzzle of **binary shape thinning** — a foundational step in OCR, fingerprint minutiae extraction, handwriting recognition, and shape analysis. In this repository, **Group 9** (INF605 Image Processing and Computer Vision, Türk-Alman Üniversitesi) implements, dissects, and upgrades the classic **Zhang–Suen Fast Parallel Thinning Algorithm (1984)** into **TG-ZS (Topology-Guarded Zhang–Suen)**.

What you'll find inside:
- A **vectorized, from-scratch NumPy/SciPy implementation** of Zhang–Suen, Gonzalez & Woods Hit-or-Miss thinning, and **TG-ZS** (`src/all_in_one_extended.ipynb`).
- **Four targeted fixes** (W1 Lü–Wang, W2 Component Guard, W3 Staircase Cleanup, W4 Scale-Aware Spur Pruning) with toggleable switches for ablation testing.
- **Interactive ipywidgets explorer** to compare random samples across **6 bundled datasets** (plus optional SOCOFing fingerprints and custom local images).
- Complete **theory notes**, **flowcharts**, **presentation slides**, **results PDF**, and **final report**.

---

## ⚡ Meet TG-ZS: Our Extension at a Glance

Classic Zhang–Suen is fast and elegant, *but* it has a few mischievous quirks on tricky shapes: it can chew down 2-pixel diagonal tips, erase tiny components like the dot on an `i`, leave stair-stepped redundant pixels, and grow little noisy "hairs" (spurs) along bumpy edges.

**TG-ZS** keeps the parallel spirit of Zhang–Suen and adds four clean guards:

| Module | Origin | What It Fixes | How It Works |
| :---: | :--- | :--- | :--- |
| **W1** | Lü & Wang (1986) | Diagonal 2-px tips getting eaten from both ends | Raises the neighbor lower bound from `B(P1) >= 2` to **`B(P1) >= 3`** (`lu_wang=True`) |
| **W2** | **Ours** | Tiny shapes or dots vanishing completely | **Component Guard**: uses 8-connected labeling; if a pass would wipe out *every* pixel of a component, one pixel is spared (`guard=True`) |
| **W3** | Gonzalez & Woods | Jagged 2-px diagonal "staircases" | Repeatedly applies 4 rotated **hit-or-miss** corner masks (`m-connectivity`) until the skeleton is strictly 1-px wide (`strict=True`) |
| **W4** | **Ours** | Boundary noise turning into false branches (spurs) | **Scale-Aware Spur Pruning**: computes Euclidean distance transform `r`, walks from every endpoint to a junction `J`, and deletes the branch only if `len(path) < alpha * r(J)` |

> **Idempotent Bonus:** After W4 removes a spur, TG-ZS runs a quick clean-up pass (W1 + W2) and staircase removal (W3) so that `tg_zs(tg_zs(x)) == tg_zs(x)`. Feed it its own output and nothing changes!

<div align="center">

<img src="data/TG-ZS_flowchart.png" alt="TG-ZS Flowchart" width="92%">

*Complete pipeline of `tg_zs(binary, alpha=1.0, lu_wang=True, guard=True, strict=True)` — every box maps directly to the code in `src/all_in_one_extended.ipynb`.*

</div>

---

## 🔬 How Parallel Thinning Actually Works

### 1. The 3 × 3 Neighborhood

Every foreground pixel `P1 = 1` checks its eight surrounding neighbors clockwise from North (`P2`) back to North-West (`P9`):

<div align="center">
  <img src="data/Designations%20of%20the%20nine%20pixels%20in%20a%203%20x%203%20window.png" alt="3x3 Window Designations" width="520">
</div>

Two simple numbers decide whether `P1` is safe to peel:
- **`B(P1)`** — total number of foreground neighbors around `P1`.
  - Classic Zhang–Suen: `2 <= B(P1) <= 6` (keeps endpoints with 1 neighbor and interior pixels with 7–8).
  - TG-ZS (with W1 Lü–Wang): `3 <= B(P1) <= 6` (also protects 2-pixel diagonal tips).
- **`A(P1)`** — number of **`0 → 1` transitions** while walking the ring `P2 → P3 → P4 → P5 → P6 → P7 → P8 → P9 → P2`.
  - A pixel can only be deleted if **`A(P1) == 1`** (its foreground neighbors form a single unbroken arc).

<div align="center">
  <img src="data/counting%20the%2001%20patterns%20in%20the%20ordered%20set%20P2,%20P3,%20P4,%20....%20P8,%20P9.png" alt="Counting 01 transitions" width="500">
</div>

Look at the diagram above: walking around `P1`, there are **two** `0 → 1` transitions, so **`A(P1) = 2`**. That means `P1` is a **bridge** holding two separate foreground groups together. Deleting it would snap the shape in half — so the algorithm leaves it right where it is!

### 2. Why Two Sub-Iterations?

If you deleted every boundary pixel at once, a 2-pixel-thick stroke would evaporate into thin air. Instead, each iteration freezes the current image and runs **two directional passes**:

| Sub-Iteration | Directional Conditions (must both equal `0`) | Pixels Targeted |
| :---: | :--- | :--- |
| **Pass 1** | `P2 · P4 · P6 = 0` &nbsp;and&nbsp; `P4 · P6 · P8 = 0` | South-east boundary points & north-west corner points |
| **Pass 2** | `P2 · P4 · P8 = 0` &nbsp;and&nbsp; `P2 · P6 · P8 = 0` | North-west boundary points & south-east corner points |

Within each pass, **all** qualifying pixels are marked on the frozen image *first*, then deleted **simultaneously**. Order does not matter — that's what makes the rule genuinely **parallel**.

### 3. The Textbook Roots (Gonzalez & Woods, Chapter 9)

Before jumping into Zhang–Suen, the repository also covers the classical morphological foundations from *Digital Image Processing* (Chapter 9):

- **Sequential Hit-or-Miss Thinning** (`A ⊗ {B}`): rotates structuring elements `B¹` through `B⁸` clockwise by 45° and peels one direction per pass, finishing with conversion to **m-connectivity** to remove redundant paths.
- **Morphological Skeletons & Maximal Disks** (`S(A)`): finds the centers of maximal disks fitting inside `A`, computed via repeated erosions and openings — and fully reconstructible if you keep each erosion level `k`!

<div align="center">
  <img src="data/Thinning%20of%20binary%20shapes.png" alt="Thinning of binary shapes with B1 to B8" width="48%">
  &nbsp;&nbsp;
  <img src="data/skeletons.png" alt="Morphological skeletons and maximal disks" width="48%">
</div>

---

## 🎨 Handwriting & Multi-Dataset Showcase

Shapes are fun, but real-world ink is where thinning algorithms earn their stripes. Watch how **Zhang–Suen** and **TG-ZS** peel the HCL2000 Chinese dragon character (`hcl_long.png`) side by side:

<div align="center">
  <img src="assets/thinning_evolution_handwriting.gif" alt="Handwriting skeletonization on HCL2000 hcl_long" width="95%">
</div>

And here is a rapid tour across **all 6 datasets bundled in `src/data/`** using the exact 5-panel comparison view from `src/all_in_one_extended.ipynb` (Original → Binarized → Zhang–Suen → TG-ZS → Difference Map). Keep an eye on **`heart-1`**: classic Zhang–Suen loses the vertical line pointing into the bottom tip of the heart, while **TG-ZS** preserves it cleanly!

<div align="center">
  <img src="assets/dataset_showcase_comparison.gif" alt="6-Dataset Comparison Showcase" width="98%">
</div>

### Snapshot Metrics (Measured Directly from `all_in_one_extended.ipynb`)

Measured with `src/all_in_one_extended.ipynb`'s exact preprocessing (`prepare` + `binarize`) and best-of-3 timing on representative samples from `src/data/`:

| Dataset | Sample | Resolution | Foreground px | ZS Skeleton px (iters) | ZS Time | TG-ZS Skeleton px | TG-ZS Time |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **MPEG-7 Shapes** | `teddy-1` | `122 × 180` | 6,897 | 205 (27 it) | 11.22 ms | 182 | 25.84 ms |
| **MPEG-7 Shapes** | `heart-1` | `192 × 232` | 28,980 | 175 (45 it) | 26.02 ms | **234** | 66.57 ms |
| **MPEG-7 Shapes** | `apple-1` | `128 × 128` | 6,984 | 83 (33 it) | 10.51 ms | 78 | 23.29 ms |
| **MNIST** | `mnist_05149` | `112 × 112` | 2,394 | 172 (8 it) | 2.54 ms | 157 | 6.70 ms |
| **HCL2000** | `hcl_long` | `152 × 152` | 1,798 | 414 (4 it) | 2.16 ms | 377 | 7.58 ms |
| **HCL2000** | `hcl_yong` | `152 × 152` | 3,526 | 415 (8 it) | 3.65 ms | 382 | 10.53 ms |
| **Oracle-MNIST** | `oracle_01474` | `112 × 112` | 1,555 | 203 (5 it) | 1.77 ms | 205 | 5.79 ms |
| **Page Scan (OCR)** | `page_left` | `382 × 384` | 26,035 | 6,133 (5 it) | 9.55 ms | 5,986 | 54.27 ms |
| **IAM Handwriting** | `iam_r06-137_line1` | `90 × 965` | 3,337 | 1,385 (4 it) | 4.26 ms | 1,316 | 17.96 ms |

*Runtime note: TG-ZS typically takes ~2.5×–3.5× longer than raw Zhang–Suen on single shapes (and slightly more on dense OCR pages) because it runs 8-connected component labeling (`ndimage.label`) per pass, staircase hit-or-miss cleanup, Euclidean distance transform, and endpoint-to-junction spur walking. Still milliseconds per image!*

---

## 💻 Quick Start

### 1. Clone & Install

```bash
git clone [https://github.com/emreberkayguntekin/Parallel-Thinning-of-Binary-Shapes.git](https://github.com/emreberkayguntekin/Parallel-Thinning-of-Binary-Shapes.git)
cd Parallel-Thinning-of-Binary-Shapes
pip install numpy scipy matplotlib pandas pillow ipywidgets
```

*(Optional: install `scikit-image` if you want to pull `skimage.data.page()` or compare against `skimage.morphology.skeletonize`.)*

### 2. Launch the Interactive Explorer

Open [`src/all_in_one_extended.ipynb`](src/all_in_one_extended.ipynb) in Jupyter Lab / VS Code and run the cell. You'll get a live dropdown + **"Random image + compare"** button across all datasets!

### 3. Minimal Python API Usage

Every function in `src/all_in_one_extended.ipynb` is clean and standalone:

```python
# Classic Zhang-Suen (1984)
zs_result = zhang_suen(binary_image, keep_snapshots=True)
print(f"Done in {zs_result.iterations} iterations ({zs_result.time_ms:.2f} ms)")

# Full TG-ZS (ours): W1 + W2 + W3 + W4
tg_skeleton = tg_zs(binary_image, alpha=1.0, lu_wang=True, guard=True, strict=True)

# Ablation mode: turn all switches off -> recovers original Zhang-Suen
baseline = tg_zs(binary_image, alpha=0.0, lu_wang=False, guard=False, strict=False)

# Visualize agreement & differences
diff_rgb = difference_map(binary_image, zs_result.skeleton, tg_skeleton)
# White = both agree | Blue = Zhang-Suen only | Orange = TG-ZS only
```

| Parameter | Default | Role |
| :--- | :---: | :--- |
| `alpha` | `1.0` | **W4** pruning strength (`0` = disabled; higher values prune more aggressively relative to local stroke radius `r(J)`) |
| `lu_wang` | `True` | **W1** raises `b_min` from `2` to `3` to preserve diagonal stroke tips |
| `guard` | `True` | **W2** enables the 8-connected component guard so no component vanishes |
| `strict` | `True` | **W3** runs hit-or-miss staircase cleanup for a strictly 1-px skeleton |
| `return_result` | `False` | Returns a `ThinningResult` dataclass (`skeleton`, `time_ms`, `deleted`, `snapshots`) |

---

## 🗂️ Repository Structure

```text
├── assets/                                  # Animated GIF demos for this README
│   ├── thinning_evolution_shape.gif
│   ├── thinning_evolution_handwriting.gif
│   └── dataset_showcase_comparison.gif
├── data/                                    # Theory notes & explanatory diagrams
│   ├── TG-ZS_flowchart.png
│   ├── Designations of the nine pixels in a 3 x 3 window.png
│   ├── counting the 01 patterns in the ordered set P2, P3, P4, .... P8, P9.png
│   ├── Thinning of binary shapes.png
│   ├── skeletons.png
│   ├── zhang-suen-thinning.md
│   ├── thinning_notes.md
│   ├── skeletons_notes.md
│   └── morphology_notes.md
├── docs/                                    # References, slides, & revised notes
│   ├── Parallel Thinning of Binary Shapes.pptx
│   ├── Parallel_Thinning_Enhanced_Revised.pdf
│   ├── References.md
│   └── prompts_parallel_thinning.md
├── report/
│   └── Parallel_Thinning_of_Binary_Shapes.pdf
├── results/
│   └── results.pdf                          # Full exported visual comparisons & plots
├── src/
│   ├── all_in_one_extended.ipynb            # Extended self-contained notebook + interactive UI
│   ├── parallel_thinning_all_in_one.ipynb   # All-in-one notebook
│   ├── parallel_thinning.ipynb              # Core implementation notebook
│   └── data/                                # Bundled test image datasets
│       ├── shapes/                          # MPEG-7 binary silhouettes (10 samples)
│       ├── mnist/                           # Handwritten digits (8 samples)
│       ├── hcl2000/                         # Chinese handwriting characters (8 samples)
│       ├── oracle/                          # Noisy ancient Oracle-MNIST glyphs (8 samples)
│       ├── iam/                             # Scanned English handwriting lines (3 samples)
│       └── page_scan/                       # Noisy printed OCR page halves (2 samples)
└── README.md
```

---

## ⚠️ Caveats & Known Limits

- **Heavy salt-and-pepper noise:** Because **W2 (Component Guard)** faithfully preserves *every* 8-connected component, an isolated 1-pixel noise speck will be treated as a real object and kept. Denoise heavily speckled scans before thinning!
- **Large `alpha` values:** Setting `alpha` too high in **W4** will start trimming genuine short branches or sharp shape corners, reducing fidelity.
- **Notebook fallback data:** `src/all_in_one_extended.ipynb` expands local samples via augmentation (and generates synthetic ridges if `kagglehub` is unavailable for SOCOFing fingerprints) so you can always reach `MIN_IMAGES_PER_DATASET = 100` even offline.

---

## 📚 Key References

1. **Zhang, T. Y., & Suen, C. Y. (1984).** A fast parallel algorithm for thinning digital patterns. *Communications of the ACM*, 27(3), 236–239. DOI: [`10.1145/357994.358023`](https://doi.org/10.1145/357994.358023)
2. **Gonzalez, R. C., & Woods, R. E. (2018).** *Digital Image Processing* (4th ed.), Chapter 9: Morphological Image Processing. Pearson.
3. **Lü, H. E., & Wang, P. S. P. (1986).** A comment on "A fast parallel algorithm for thinning digital patterns." *Communications of the ACM*, 29(3), 239–242.
4. **Lam, L., Lee, S.-W., & Suen, C. Y. (1992).** Thinning methodologies — A comprehensive survey. *IEEE TPAMI*, 14(9), 869–885.
5. **Guo, Z., & Hall, R. W. (1989).** Parallel thinning with two-subiteration algorithms. *Communications of the ACM*, 32(3), 359–373.

See [`docs/References.md`](docs/References.md) for the full bibliography.

---

## 👥 Project Team — Group 9

| Name | Student ID | Email |
| :--- | :---: | :--- |
| **Emre Berkay Güntekin** | `250503069` | e250503069@stud.tau.edu.tr |
| **Kerem Özdemir** | `220503048` | e220503048@stud.tau.edu.tr |
| **Mustafa Kaya** | `200503020` | e200503020@stud.tau.edu.tr |

<div align="center">

*Made with ☕, NumPy broadcasting, and a healthy respect for 8-connectivity.*

</div>
