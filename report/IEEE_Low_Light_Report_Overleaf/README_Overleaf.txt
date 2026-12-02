IEEE LaTeX report files

Files:
- main.tex: main IEEE conference paper source.
- references.bib: BibTeX references.
- figures/: figures copied from the existing report folder.
- tables/: existing CSV tables copied from the existing report folder.

How to use in Overleaf:
1. Create or open an IEEE Conference Template project.
2. Upload the contents of this ZIP (main.tex, references.bib, figures/, tables/).
3. Set main.tex as the Main document if Overleaf does not select it automatically.
4. Recompile.

Important:
- This is a structured draft, not a submission-ready paper.
- Complete the comments in main.tex, especially the exact adaptive-gamma
  implementation, training configuration, brightness-stratified numerical
  results, related work, and discussion.
- Check every reference and add the remaining verified sources.
- The two Gamma 0.7 result rows are intentionally kept separate: the main
  comparison and the separate gamma-strength ablation are different records.
