# IEEE LaTeX Report Files

## Project

**Title:** Task-Aware Low-Light Image Enhancement for Robust Object
Detection\
**Dataset:** ExDark\
**Object detection model:** YOLO26s

## Files

-   `main.tex`: Main IEEE conference paper source.
-   `references.bib`: BibTeX bibliography.
-   `figures/`: Figures copied from the existing report folder.
-   `tables/`: CSV tables copied from the existing report folder.

## How to use the files in Overleaf

1.  Create a new project using an IEEE Conference Template, or open your
    existing IEEE conference project.
2.  Upload `main.tex`, `references.bib`, and the complete `figures/` and
    `tables/` folders, preserving their folder names.
3.  If Overleaf does not select it automatically, set `main.tex` as the
    Main document.
4.  Select a LaTeX compiler compatible with the packages used in the
    source.
5.  Recompile the project.
6.  Check the compilation log and resolve any missing-file, package,
    bibliography, or table-formatting errors.

## Important research and consistency checks

-   This project is a structured research-paper draft, not a
    submission-ready paper.
-   The current main test comparison contains three conditions: Original
    images, Fixed Gamma 0.7, and Zero-DCE++.
-   Do not describe Adaptive Gamma as one of the three current main
    comparison methods. Earlier Adaptive Gamma results are not part of
    the current main comparison.
-   Keep the two Gamma 0.7 result records separate:
    -   The Fixed Gamma 0.7 result in the main comparison is from the
        test-set experiment.
    -   The Gamma 0.7 result in the gamma-strength ablation is from the
        separate validation ablation study. These results come from
        different experimental records and must not be merged or
        substituted for one another.
-   Complete and verify any comments or placeholders remaining in
    `main.tex`, especially the exact Zero-DCE++ implementation and
    preprocessing details, YOLO26s training and evaluation
    configuration, and the procedures used to calculate brightness and
    error-analysis results.
-   Check that the numerical values in the paper match the corresponding
    CSV files. In particular, verify all brightness-stratified results,
    per-class metrics, false-positive counts, and confusion-matrix
    interpretations before making claims.
-   Explain the findings objectively. The current results do not show
    that one enhancement method is best across every metric and
    brightness group.
-   Check every bibliographic entry in `references.bib`, verify that
    each source supports the associated claim, and add any remaining
    relevant and verified references.
-   Confirm that every figure and table filename referenced in
    `main.tex` exists in the uploaded folders and that all CSV tables
    fit the IEEE conference page layout.
-   Follow the target conference's author instructions for page limits,
    formatting, references, and page numbering before submission.

## Current main test results

  Method              Precision   Recall    mAP50   mAP50-95
  ----------------- ----------- -------- -------- ----------
  Original               0.7771   0.6965   0.7737     0.5171
  Fixed Gamma 0.7        0.7900   0.6758   0.7685     0.5157
  Zero-DCE++             0.7675   0.6844   0.7700     0.5165

## Separate Gamma-strength validation ablation

  Enhancement     Precision   Recall    mAP50   mAP50-95
  ------------- ----------- -------- -------- ----------
  Original           0.8001   0.7224   0.8004     0.5315
  Gamma 0.5          0.7745   0.6935   0.7673     0.5015
  Gamma 0.7          0.7897   0.7143   0.7910     0.5226
  Gamma 0.9          0.8012   0.7157   0.7987     0.5307

**Note:** The validation ablation results above are separate from the
main test-set comparison. Do not compare or combine their values as if
they came from the same evaluation split.

------------------------------------------------------------------------

**End of README**
