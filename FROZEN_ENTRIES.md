# Registry of frozen entries

Companion file of `PROTOCOL_v1.0.md` (Appendix B). It records what was frozen on the hidden test set **before any human annotation of that set existed** and before any scoring.

- Freeze record written on: 2026-12-23T01:52:10+0100 (local time of the organiser).
- Scope: 1,000 hidden patients, 6,000 photographs.
- The freeze record itself is a private file (it lists one hash per prediction file). Its SHA-256 is `02787e46fd0a646cea8a9ef81cbd820f8f5bf713d9cf22767eae72ad1105841d`.
- Global fingerprint of the freeze: `a040f29f96b38de86c521b4a7df556586c61519d6b982b1387c1c49bb30f611f`. It is the SHA-256 of the canonical JSON of the freeze record (keys sorted, compact separators, UTF-8), computed without its date, environment and global-fingerprint fields.
- Fingerprint of the 6,000 hidden photographs: `5dd21b2eb680d98915266cd8acdf878d87944a7d5f9855f303d2187f6fb90a7a`.

A date written in a file proves nothing by itself. What makes this freeze verifiable is the public timestamp of this deposit: any later change to the weights, the settings or the predictions would change the hashes below.

## 1. Weights

| Entry | Component | Size (bytes) | SHA-256 of the weights file | Identical to the copy in production |
|---|---|---|---|---|
| R1 | U-Net | 97907799 | `cb42785ce7fc00b440c46a9cb420be7c70924ac112619d56878a11970f722240` | yes |
| R1 | DeepLabV3+ | 89922267 | `172d998f0f80769b52aa8dea760c83c7972dc56fbfb0b6f07ccc29fa288a177c` | yes |
| R1 | PSPNet | 86007647 | `7c2231ca2754317b30f605ce50ba58bded24b9afa2759b69f49508f8a6a80e1d` | yes |
| R1 | U-Net++ | 104508023 | `5904776b625c7fa1f3cf14e9a9790546e98f72b21bb369a94c759938c829cb70` | yes |
| R1 | SegFormer | 87650823 | `a782b7b179ec5d2b2bb4f3fe188854d2bc3f9e884af61cb087eafbb5456ac401` | yes |
| AlphaDent YOLOv8 | Public model of the AlphaDent authors (9 classes, 960 px), as published | 144030205 | `469a963e558557b76484557b32f64da8e6289105fc895ccb5c925da13545cc6b` | not applicable |

Entry R1 is the October 2026 ensemble of the five networks above. Entry R2 (retrained models), nnU-Net and the large models are **not registered at this date**: they are added by amendment before they are scored (protocol, section 14).

## 2. Settings of entry R1

- Settings file, SHA-256: `42d0eeefe3f37ece91745822c638018e0ed16e181f3bd314bd7c4c2ab34ac530`.
- Vote weights: U-Net 1, DeepLabV3+ 1, PSPNet 0, U-Net++ 2, SegFormer 2.
- Decision thresholds: calculus 0.15, caries 0.3, gingivitis 0.1, crown or restoration 0.2.
- Minimum lesion area at 512 pixels: calculus 48, caries 12, gingivitis 48, crown or restoration 200.
- Chosen on the internal validation set (300 patients) on 7 October 2026. Nothing was tuned on the hidden test.
- Patient-level screening thresholds file, SHA-256: `23cc943a658c82f65dc733725cd89b9bbb80bf85bd54cac6a3fd020b7a943c7e`.
- AlphaDent YOLOv8: image size 960, mask confidence 0.25, scoring confidence 0.01.

## 3. Predictions on the hidden test

Each set holds one file per photograph (6,000 files). Two fingerprints are given: one over the files as stored, one over their array contents.

| Set | Outputs stored | End of computation | Fingerprint of the files | Fingerprint of the contents |
|---|---|---|---|---|
| lot_cache | Entry R1: the five networks and five vote variants (soft, hard, tuned, tuned with small-lesion filter, tuned with test-time augmentation) | 2026-12-23T01:34:25 | `720a0e5a54846ee8a55b518b0489c437f8013b950ca874c07e984c5cbc30f2fc` | `3ffdee8beab818aec6d354503a5dc2106a9ee046d1bade45ace4534ec90d0c63` |
| lot_cache_yolo | AlphaDent YOLOv8, as published (mapped classes and native classes) | 2026-12-23T01:51:15 | `9936619d955fb093866b36f3c71243da15b84e593ebd4e92ca6dc63e9dedde14` | `a201305c8400e4defa4beae49f68d142bc5d09e98fd2b363c9777247c529b72f` |
| probas_reduites | Entry R1: reduced-size probability maps | same run as the first set | `6f704a2928d8fd6cad33ae8f00ac9ea88bf15f821f7080cdb2f35f17d4d90c93` | `5dc65e373221f921aa931db2032c1f28838d6d0b6d8edef833f117ec2215adad` |

No photograph is missing and none is in excess in any set.

Derived files (per-photograph scores and patient-level screening scores computed from the predictions, without any reference annotation):

| File | Size (bytes) | SHA-256 |
|---|---|---|
| `scores/lot_cache.jsonl` | 10965081 | `55fb609922d2d7ec3adced68819b9c82c0227d9b5fdd9bde48cc42d0a6e8670d` |
| `scores/lot_cache_yolo.jsonl` | 11259807 | `5ce00397142c6323c0415b180b3625b5676c1f7985ddac45badfbbdc35187974` |
| `yolo_polygones/lot_cache_yolo.jsonl.gz` | 11031761 | `c1e8ce690376ac64229e987a151ed05eebfc0cabb951daa39ce4673d268ce3cc` |
| `scores/depistage_patients.json` | 905172 | `ae5d12848087cd765f54eac19f800421bb12c0a6f275332d4bf0fc5811924151` |
| `scores/depistage_patients_yolo.json` | 134654 | `c56e145f732dc00ad1051a1a0168820467b0373d1e4f38c0f28124968df08158` |
| `predictions/lot_cache/_meta.json` | 610 | `9c35491341b46b567134bb69222031d99a12537f4ae19d4797937673d48c7864` |
| `predictions/lot_cache_yolo/_meta.json` | 422 | `11fb0f626acc67ff3b89795b4fb261e14190fdebb25c739f46c810bf362ee7ef` |

## 4. Code used for the freeze

| File | SHA-256 |
|---|---|
| `01_inventaire.py` | `fdb555ef5fbc5d46f55b663b65e90001b9d1a14c0588e9bece594dd5a2d8eb57` |
| `02_predire.py` | `e9302477fb1e547430aee28f6d3906def31227ae99a0623b08fce3032d97795d` |
| `03_predire_yolo.py` | `f2f48449f2d03ed857c34929ff7c919b3f09c9875be552e8f6258ba3490eec17` |
| `05_tirage_or.py` | `081961439ea1a44640db6ad521b850171c2e0f8831e2d03801ec0f6f2d050d59` |
| `08_predictions.py` | `f5b6c086607075eba0b52066111c53a617d486b79b0188b936e12ee300451d90` |
| `12_reglages.py` | `9c2f807e584fa8575cac8f059e4e33e15f70e60331faf20a49fcd8083ffb7c74` |
| `preprocessing.py` | `1dbb1733b71ed5b10df4b733d9a9fee7b4f758cd6fdc32fb53bf650dcfe889fc` |
| `inference.py` | `3e826359c6153fd01aa09e1dc20c40fc0f968e015efd8c701ccb7dd8b091c658` |
| `config.py` | `a4b832d1561d66ba3cee591800b7bfb74ff4cce7db6aa8504f55081cc589ba3d` |
| `predire_mouthcare.py` | `a1a61dfeeebe163633663bb09140b24394476d58ef478886c4312dfdfd5ac45f` |
| `repondre_yolo.py` | `d4add8bba982b73375230018b72239f9f517450d60f130baae51914adcb05d7c` |

The code is published with the results (protocol, section 13).

## 5. Gold-200 draw

- Seed: 20261223. Drawn on 2026-12-23T00:12:30, list fixed on 2026-12-23T00:37:51.
- SHA-256 of the 200 patient numbers, sorted and comma-separated (protocol, Appendix D): `14bf841b23338a4d1490114baaef2329590fb90e987e690bd257f45fc557e0ed`.
- The list itself is private.

## 6. Environment

- Machine: arm64, macOS-26.4.1-arm64-arm-64bit; Python 3.12.13, NumPy 2.4.4.
- Predictions computed on the Apple GPU backend (MPS); a comparison with CPU computation on a sample was recorded before the choice (control files hashed in the freeze record).
