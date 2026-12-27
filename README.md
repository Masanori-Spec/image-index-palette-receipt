# ImageIndexPaletteReceipt v1.0

[配布ZIPをダウンロード](./ImageIndexPaletteReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration and regression receipts for Java **IndexColorModel**, a compatible byte Raster and a four-pixel BufferedImage. Palette index, decoded ARGB, nearest inverse index and physical sample width are different observations. A read-then-write of the same ARGB may change the numeric index, even where the visible color is identical. Compare explicitly permitted operation sequences, find the fewest changes preserving selected observations and verify the entire receipt on the real JDK.

Example: palette entries 0 and 1 are both opaque red. A pixel stored at index 1 read with getRGB then written with setRGB becomes index 0. The first contract selects a raw sample write preserving index 1 and ARGB red. A different example uses two alpha-zero colors with different hidden RGB: the automatic transparent index redirects both alpha-zero queries, and hidden RGB can change.

## Run offline

Linux, Python 3.12 standard library and OpenJDK 21.0.13.1 source-file launcher, headless Java2D. No packages, network, actual image files, renderer, real user data or decoder. Only fixed synthetic palettes and a four-pixel raster; other runtime/platform returns HOLD.

From extracted root (fresh output paths):

```sh
python3 -B image_index_palette.py plan examples/01-duplicate-index-roundtrip-repair.json --out receipt.json --export replay
python3 -B image_index_palette.py check examples/01-duplicate-index-roundtrip-repair.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir evidence
```

Compare replay/trace.json, Main.final and Main.evidence.json. The included walkthrough is a real execution. Exit 0 match/repair or check success, 3 HOLD, 2 invalid input or output conflicts.

## Contract

Version 1, 1–8 steps, 1–4 named fixtures, 1–60 uniquely named views. Each fixture has:

- `bits`: 1..8; `palette`: 1..8 unsigned integer ARGB values, length ≤ 2^bits. Colors 0..4294967295 (decimal JSON). Alpha/red/green/blue bytes, e.g. 4294901760 = ffff0000.
- `mode`: 0 constructor with hasAlpha=false (input alpha ignored, explicit transparent index still honored), 1 hasAlpha=true, 2 validBits constructor including input alpha and BigInteger mask.
- `valid`: nonzero valid-bit mask bounded by palette size (used only in mode 2). `transparent`: -1 automatic/no forced slot or valid palette index (applies only modes 0/1). In mode 2 this supplied field is ignored; transparent index determined by native valid palette.
- `queries`: four unsigned ARGB query values. `pixels`: four supplied raw sample integers -1..257, exercising bounded mask/truncation. Java writes into actual compatible byte raster.

Operations `{"op":"...", "args":[...]}`: noop, reset; entry(index,ARGB), swap(i,j), bits(newBits), mode(constructor), valid(mask), transparent(index); query(slot,ARGB); write_raw(slot,sample), write_rgb(slot,ARGB), write_query(pixelSlot,querySlot), roundtrip(slot), roundtrip_all. All index/query/pixel slots explicitly bounded. Model configuration operations rebuild a new native color model/raster and copy current raw samples; new physical sample width may truncate. Entry/swap deliberately do not remap color-role indices. Dynamic invalid palette index/mask/bit capacity returns a wrapper guard without calling the invalid constructor. Reset reconstructs initial fixture and increments epoch. No arbitrary Java input or deserialization.

Each step declares old and 1–5 distinct choices, first is proposed baseline. A view specifies fixture, stage 0 initial or later post-operation, metric, target old/candidate/soft. Metrics include complete state, configuration, pixels_raw, pixels_rgb/hex, query_indices/rgb, effective_palette, valid_mask, transparent_pixel, transparency, has_alpha, effective_alpha_class, transparency_metadata_diff, decode_mask/sample_mask, fixed probe colors and validity, query_ideal_rgb_ids/rgba_ids, distance deltas, query_tie_count (RGBA metric ties), pixel_noninvertible_slots, pixel_color_loss_slots, same_color_index_changed_slots, same_index_color_changed_slots, and more. ARGB queries are exercised both via getDataElements and real BufferedImage.setRGB; pixel reads are from actual BufferedImage and raw raster sample. Palette inverse and pixel inverse diagnostics are the predicted next read-write roundtrip at that stage; actual timeline changes are separate. Output evidence is deterministic canonical JSON bytes, not a PNG or other file format.

Planner minimizes changed sites, then changed observation values relative to proposal, then lexicographic choice indices; it proves the entire first feasible depth. Cap 1..10000 default 10000. Infeasible, cap before complete proof, unsupported runtime or model/native mismatch returns HOLD without a selected recipe. Known guard is a certified bounded wrapper outcome, not a guarantee of arbitrary invalid constructor behavior. No optimality outside explicit candidate steps.

## Observed pinned behavior

- Duplicate ARGB entries are not invertible as IDs; nearest search picks first equally scoring valid entry in this scope. RGB read/write may preserve visible value while changing sample.
- Alpha-zero query with known transparent index redirects to that index regardless of hidden RGB. The explicit transparent slot overrides an earlier naturally transparent slot in modes 0/1. The forced slot retains RGB and alpha becomes zero.
- Mode 0 ignores input alpha but can force a transparent index. Mode 2 excludes invalid entries from inverse search; invalid holes have zero effective ARGB. An opaque model can decode an invalid sample to zero ARGB despite hasAlpha=false. A numeric index outside valid entries may mask to a valid palette value; validity is a separate observation.
- For declared pixel bits 1,2,4, compatible raster sample is packed at that width; other 1..8 widths here use an 8-bit sample. Observed decode mask rounds declaration to 1,2,4,8 (3→4,5..7→8). A 3-bit declared model can store raw 16 in its 8-bit raster and decode it as slot 0 while isValid(16) is false. Rebuild to 4-bit can truncate raw 16 to 0 but preserve decoded color. Bits and storage masks and validity must not be conflated.
- For opaque all-gray valid entries the measured inverse rule projects RGB to rounded integer gray using (77R+150G+29B+128)/256 truncated to integer, then first closest gray. Ordinary opaque non-gray uses squared RGB distance; alpha-capable models use squared RGBA except transparent redirect. Independent exhaustive scoring records where actual index differs from simple 3D/4D Euclidean minima. These metrics are channel-space distances, not perceptual color difference or general quantization policy. Dense gray grid independently found 628 differences from rounding .299R+.587G+.114B, while integer projection matched all 165,464 queries.
- Forced transparent slot can leave metadata TRANSLUCENT even when all effective valid alpha values now are 0/255 (e.g. the only partial-alpha entry was forced to zero). Effective-alpha classification and native metadata are recorded separately.

Official API documents palettes, optional valid bits, transparent slots, transfer type and closest return color. Exact mask promotion, first-tie, integer grayscale weights, redirect ordering and metadata residual above are **observations of pinned implementation**, not a universal Java guarantee. Only byte transfer type, 1–8 entries, 1..8 pixel declarations, nonempty valid masks, fixed raster. No larger/ushort palette, color space conversion, file parsing, image quantizer, dithering, gamma/perceptual matching, rendering, arbitrary model, concurrent mutation or real image analysis.

## Evidence and difference

The native API supplies the operations; this tool adds constrained migration search and exact index/ARGB/validity evidence with explicit competing distance criteria. Prior PaletteIndexBerth aligns CPAL font palette roles, RolePaletteBerth and IndexAtlasBerth preserve existing PNG colors and role/index correspondence, PsdIndexAlphaBerth converts format transparency, IndexTide uses palette numbers for animation. ImageIndexPaletteReceipt specifically diagnoses JDK color model inverse/physical sample behavior, not image conversion/reindexing pipeline.

Independent functional model: all valid candidate distances sorted independently, compares all actual Java observations and every finite candidate. Broad tests and separate direct Java sweep validate masks, constructors, lookup and actual BufferedImage write/roundtrip. Public CLI, replays, malformed inputs and native discrepancies are tested. See VALIDATION.md.

Official Java SE 21 references:
- [IndexColorModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/IndexColorModel.html)
- [ColorModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/ColorModel.html)
- [BufferedImage](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/BufferedImage.html)
- [Raster](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/image/Raster.html)

MIT, retaining inherited scaffold notices. Independent implementation/public API measurements only; no JDK source copied.
