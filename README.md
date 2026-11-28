# Laundry Sorter: MLME mini-project (Kristine Fogh Andersen, MED7, AAU)

Classifies a photo of one garment into a wash pile: whites/lights, darks or colours.
Three approaches are compared on the same garment-based train/test split:
E1 rule baseline, E2 k-NN / SVM on HSV colour histograms, E3 transfer learning in Edge Impulse.

## Folders
1_dataset      laundry_dataset.zip = all 135 photos (45 garments x 3), split by garment into
               train/ (30 garments) and test/ (15 garments), plus labels.csv.
               labels.csv = one row per photo (garment, class, split, borderline, description).
               laundry_dataset_tracker.xlsx = labelling rule and garment list.
2_notebook     laundry_sorter_E1_E2.ipynb (E1 + E2, and E3 results from Edge Impulse).
               Run in Google Colab: upload 1_dataset/laundry_dataset.zip, then Runtime > Run all.
               results/ = figures and result tables from the run.
3_edge_impulse Links and results for E3 (Edge Impulse project).
4_app          laundry_sorter_app.html: optional "correct me" demo. Open in Chrome.
               k-NN (E2 features) that learns from user corrections. Starts from the training photos only.
5_report       Overleaf source (main.tex, mybib.bib, figures/).
6_canvas       ML canvas hand-in (Assignment 3).

## Main results (15 held-out test garments, 45 photos)
E1 rule 47 % | E2 k-NN 91 % | E2 SVM 93 % | E3 transfer learning 73 % (78 % with augmentation)

## Still to add before the final hand-in
- Colab notebook WITH outputs (File > Download > .ipynb) -> 2_notebook
- Trained Edge Impulse model file -> 3_edge_impulse
- Demo video (or link) and the final report PDF
