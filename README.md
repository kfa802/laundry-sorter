# Laundry Sorter

**MLME mini-project** · Kristine Fogh Andersen · Medialogy MED7, Aalborg University

A system that looks at a photo of one garment and tells you which wash pile it belongs in: **whites**, **darks** or **colors**.
I compare three methods, from simple to complex, on the same photos:

| | Method | Looks at |
|---|---|---|
| **E1** | Simple rule with 3 thresholds (no ML model) | Average brightness and saturation |
| **E2** | k-NN and SVM (scikit-learn) | Color histogram (32 numbers) |
| **E3** | Transfer learning with MobileNetV2 (Edge Impulse) | All pixels |

## Results

Tested on 15 unseen garments (45 photos):

| Method | Accuracy | Size |
|---|---|---|
| E1 Simple rule | 47 % | 3 numbers |
| E2 k-NN | 91 % | 25 KB |
| **E2 SVM** | **93 %** | **18 KB** |
| E3 Transfer learning | 73 % (78 % with augmentation) | 546 KB (int8) |

The small SVM on color histograms sorted the most garments correctly, and is much smaller than the deep learning model.

## Links

- **Edge Impulse project (E3):** https://studio.edgeimpulse.com/public/1158086/live
- **Colab notebook (E1 + E2):** https://colab.research.google.com/drive/135LI56ZjE9A-BdNcRzDChXUuwJklpd12
- **Demo video:** https://youtu.be/dh4pdIn30CA

## What is in this repository

| Folder | Contents |
|---|---|
| `1_dataset` | `laundry_dataset.zip` (all 135 photos: 45 garments × 3, split by garment into 30 train / 15 test), `labels.csv` (one row per photo) and the tracker spreadsheet |
| `2_notebook` | The Colab notebook, plus result tables and figures in `results/` |
| `3_edge_impulse` | The 4 trained E3 models (`.lite`, float32 and int8 for both impulses) and `LINKS.md` with settings and results |
| `4_app` | Optional "correct me" web app: open `laundry_sorter_app.html` in Chrome. It uses the same k-NN and color histogram as E2, and remembers corrections (tap the right pile when it is wrong, and the same or similar photos are sorted right next time) |
| `5_video` | The demo video (mp4), also on YouTube (link above) |

The report (PDF) is handed in separately.

## How to run the notebook

1. Open the notebook in Google Colab (link above).
2. In the **Files** panel on the left, upload `1_dataset/laundry_dataset.zip`. Do not unzip it.
3. Click **Runtime → Run all**.
4. At the last section ("Try your own photo"), click **Cancel**, or upload a photo to test it.

## Dataset

Self-collected: 45 of my own garments (15 per pile), each photographed 3 times (flat, folded, crumpled) from above with an iPhone, on the same wooden floor under the same lamp. Photos are 640 × 640 JPEG. Garments that were hard to sort are marked as *borderline* in `labels.csv`.
