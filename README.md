# arp-crop-disease

**MAI300 Applied Research Project — Understanding Failure Modes in Crop Disease Classification: A Controlled Study of Robustness and Explainability**

This project studies why crop disease classifiers fail when visual conditions change. CNN (ResNet-50, EfficientNet-B0), Vision Transformer and CNN-ViT models are trained on PlantVillage, tested under controlled perturbations (background, illumination, blur, occlusion, scale), and evaluated cross-domain on PlantDoc field images, with quantitative explainability analysis.

- **Code (GitHub):** https://github.com/MoDev9/arp-crop-disease
- **Data and artifacts (DagsHub, DVC remote):** https://dagshub.com/mdev9/arp-crop-disease

## Current status

| Month | Milestone | Tag |
|---|---|---|
| 2 | Data acquisition, EDA, data quality assessment, category intersection, splits, DVC + MLflow setup | `v0.2-month2` |

## Repository layout

```
arp-crop-disease/
├── notebooks/
│   └── 01_data_eda.ipynb        # Month 2 pipeline: manifest, EDA, quality checks, intersection, splits
├── data/raw/
│   ├── plantvillage/            # DVC-tracked (plantvillage.dvc)
│   └── plantdoc/                # DVC-tracked (plantdoc.dvc)
├── artifacts/                   # DVC-tracked (artifacts.dvc): manifests, label map, stats, figures, MLflow store
├── configs/
│   └── preprocess.json          # resize size, PV-train / PD / ImageNet channel statistics
├── docs/                        # figures and summary tables shown on GitHub, data provenance notes
├── requirements.txt
└── README.md
```

Git tracks code, configs, docs and the small `.dvc` pointer files. The datasets and generated artifacts are stored in the DVC remote on DagsHub. The `.dvc` files record the exact hash of every file, so `dvc pull` restores the same data that produced the reported results.

## Reproducing the results

### 1. Clone and create an environment

```bash
git clone https://github.com/MoDev9/arp-crop-disease.git
cd arp-crop-disease
python -m venv .venv && source .venv/bin/activate     # or: conda create -n arp python=3.11 && conda activate arp
pip install "dvc"
pip install -r requirements.txt
```

### 2. Pull the data

The DVC remote is DagsHub storage over HTTPS. Create a free DagsHub account, copy your token from **DagsHub → Settings → Tokens**, then:

```bash
dvc remote modify origin --local auth basic
dvc remote modify origin --local user <YOUR_DAGSHUB_USERNAME>
dvc remote modify origin --local password <YOUR_DAGSHUB_TOKEN>
dvc pull
```

`--local` stores the credentials in `.dvc/config.local`, which is never committed. The files can also be browsed on the DagsHub repository page without any setup.

### 3. Run the pipeline

Open `notebooks/01_data_eda.ipynb` and run all cells. The notebook switches to the repository root, reads from `data/raw/`, and writes every output to `artifacts/`. All paths are relative, and the random seed is fixed at 42.

To check that a re-run reproduces the tracked results, compare the count-based outputs with the committed copies in `docs/`:

```bash
diff artifacts/class_intersection.csv docs/class_intersection.csv
diff artifacts/data_quality.csv docs/data_quality.csv
```

No output means the class counts and data-quality results match exactly. Figures and the MLflow store are always regenerated, so they will differ from the tracked versions even when the results are identical.

## Data

### Sources

| Dataset | Source | Version used | Role |
|---|---|---|---|
| PlantVillage | https://github.com/spMohanty/PlantVillage-Dataset (`raw/color` only) | commit in `docs/plantvillage_commit.txt` | training, validation, in-domain test |
| PlantDoc | https://github.com/pratikkayal/PlantDoc-Dataset (repository zip, train + test) | `PlantDoc-Dataset-master.zip` | external cross-domain evaluation only |

Both datasets remain under their original licences; see each source repository. Please cite the original authors when using the data.

### PlantDoc filename fixes

Six entries in the PlantDoc zip have names that collide on case-insensitive file systems (macOS, Windows), so one file of each pair would be silently overwritten on extraction. They were extracted with a `__dup1` suffix instead. The full list is in `docs/plantdoc_renames.txt`. File contents are unchanged.

### Category intersection

PlantVillage and PlantDoc folder names are mapped to a canonical `species|condition` key using keyword rules plus manual overrides (see section 5 of the notebook). The two datasets share **27 classes**.

Judgement calls, all editable in the `MANUAL` dictionary:

- PlantDoc "Soyabean leaf" → `soy|healthy` (spelling differs from PlantVillage's "Soybean").
- PlantDoc "Bell_pepper leaf spot" → `pepper|bacterial_spot`. PlantDoc does not name the pathogen, and bacterial spot is PlantVillage's only pepper disease class.
- PlantDoc "X leaf" folders without a condition (e.g. "Apple leaf") → `X|healthy`.
- PlantDoc "Tomato two spotted spider mites leaf" (2 images, a collage) is excluded, so `tomato|spider_mites` is not in the intersection.

### Cleaning and splits

1. Drop unreadable files (none found).
2. Drop every copy of an image whose MD5 appears under more than one class label (9 files, 18 images).
3. Drop exact duplicates within each dataset (keep first copy) and classes outside the intersection.
4. Split PlantVillage 70/15/15, stratified by class, seed 42. All PlantDoc images form one external evaluation set and are never trained on.

| Set | Role | Images |
|---|---|---|
| PlantVillage train | training | 25,791 |
| PlantVillage val | model selection | 5,527 |
| PlantVillage test | in-domain evaluation | 5,527 |
| PlantDoc external | cross-domain evaluation | 2,555 |

### Preprocessing contract

Images are stored raw. At load time: convert to RGB → resize to 224×224 → scale to [0, 1] → normalise with ImageNet mean/std (0.485, 0.456, 0.406 / 0.229, 0.224, 0.225). PlantVillage-train and PlantDoc channel statistics are recorded in `configs/preprocess.json` for comparison only.

## Outputs in `artifacts/`

| File | Contents |
|---|---|
| `manifest_full.csv` | every image: dataset, relative path, class, original split, MD5, size, colour mode, canonical key |
| `manifest_intersection.csv` | cleaned intersection images with `final_split` and integer `label` |
| `label_map.json` | seed and ordered class list (index = label) |
| `preprocess_stats.json` | channel statistics (copied to `configs/preprocess.json`) |
| `class_intersection.csv`, `data_quality.csv` | per-class counts, data quality checks |
| `appearance_stats.csv`, `channel_stats_raw.csv` | brightness, contrast, background and channel statistics (1,500-image samples per dataset) |
| `*.png` | EDA figures (also copied to `docs/`) |
| `mlflow.db`, `mlartifacts/` | MLflow tracking store for the run `eda_v1_27cls` |

To browse the MLflow run locally:

```bash
mlflow ui --backend-store-uri sqlite:///artifacts/mlflow.db
```

## Notes on the Month 2 run

The pipeline was first run on Google Colab and then re-run locally after moving to relative paths, sorting the manifest by path, and fixing the PlantDoc filename collisions. All count-based outputs (`class_intersection.csv`, `data_quality.csv`) are identical between the two runs. Split membership and sample-based statistics differ slightly, because the Colab run used an unsorted file order. The local run is the canonical Month 2 version.

## Known limitations

- **Possible same-leaf leakage in PlantVillage.** Several photos of the same leaf may fall into different splits and inflate in-domain scores. A perceptual-hash grouped split is planned for Month 3.
- **Noisy PlantDoc "healthy" labels.** These folders include whole fruit, stock photos and cluttered scenes.
- **Class imbalance.** About 19.5× within the PlantVillage intersection, and 54–192 images per PlantDoc class, so macro-F1 and per-class metrics are reported rather than accuracy alone.
- **Restricted label scope.** Only 27 of PlantVillage's 38 classes are used.
- **Aspect-ratio distortion.** The square 224×224 resize distorts non-square PlantDoc images.
