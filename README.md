# Footprint paper for Pattern Recognition: files

| Folder | Content |
|---|---|
| manuscript/ | Manuscript.docx (and PDF preview), highlights, cover letter draft, declaration of interest, figure ZIP, code and results ZIP |
| figures/ | Figures 1 to 8 and the graphical abstract, PNG and TIFF, 600 DPI |
| code/ | Python scripts in the order below; `manuscript_build/` holds the text and the script that builds the Word file |
| data/ | Session labels and folds for OpenAnimalTracks; list of the 895 external photos with observation numbers and licences |
| results/ | Result tables (CSV), predictions and run logs |

## Order of the scripts
1. `prep.py` resizes the OpenAnimalTracks images and scales the boxes
2. `dates.py`, `groups.py`, `folds.py` find photos of the same capture session and build the folds
3. `ext.py`, `sel.py`, `exc.py` collect and screen the external iNaturalist photos
4. `feat.py` extracts frozen features; `head.py` defines the proposed classifier; `tune.py`, `tune2.py` choose settings on validation data
5. `grid.py` trains the main model, linear baselines and ablation variants; `ft.py` trains YOLOv8n-cls; `det.py` trains the detector
6. `exte.py`, `extan.py`, `extan2.py`, `extlin.py`, `extyolo.py` external test; `e2e.py` detected against annotated boxes
7. `an.py`, `main.py`, `abl.py`, `tables.py` statistics and tables; `fig*.py`, `ga.py` figures

Paths in the scripts point to the machine used for the runs and need editing before reuse.
OpenAnimalTracks images are not included because their licence forbids redistribution.
One of its 2,469 images (a beaver photo with a Japanese file name) could not be copied, so 2,468 are used.
No number from the earlier conference paper is reused.
