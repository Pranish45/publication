# publication

Your paper proposes an **evaluation protocol for NDVI fidelity**, not a new super-resolution model. The question it answers: does Sentinel-2 ×4 super-resolution (10 m to 2.5 m) give better NDVI and vegetation maps than Bicubic, while staying faithful to what the satellite measured?

1. **Data.** Four `opensr-test` datasets: SPAIN CROPS (28 scenes, primary), SPAIN URBAN (20), NAIP (62) and SPOT (9). Each model output is compared with a harmonised high-resolution reference.
2. **Models.** Bicubic as the baseline, against SEN2SRLite (RGBN and 10-band), LDSR-S2 and SR4RS.
3. **Measurements.**
   - Image quality: PSNR, SSIM, SAM, ERGAS.
   - Vegetation: NDVI error and vegetation F1.
   - Fidelity: consistency with the native 10 m input, and `opensr-test` correctness.
4. **Diagnostic tests.**
   - A radiometric-only control separates brightness correction from real sub-10 m detail.
   - Back-projection enforces 10 m consistency, to see whether NDVI then improves.
   - A shift correction handles the SR4RS pixel offset.
   - Small correction heads, cross-fitted by acquisition, test whether NDVI-aware training helps.
5. **Statistics.** The Sentinel-2 acquisition is the independent unit. Each model is compared with Bicubic using confidence intervals, Holm correction and equivalence tests (TOST).
6. **Label validation (CROPS).**
   - 594 points, stratified by scene and 10 m NDVI.
   - Two interpreters plus adjudication.
   - Design-weighted F1 at NDVI ≥ 0.40, with a jackknife interval and a ±0.01 margin.
   - AUC and a threshold sweep as secondary results, and SR4RS as a positive control.
   - Predictions and weights frozen by hash.

**Disclose in the Methods**
- The margins were fixed after a debug run.
- The primary-endpoint rule is post hoc for SPAIN CROPS.
- The labels were revised after the first scoring.
- The 0.40 threshold is not literature-validated.

In one line for the abstract: *a controlled, acquisition-level protocol that tests whether super-resolution improves NDVI-based vegetation mapping, or only the appearance of the image.*
