<div align="center">
  <img src="./assets/hero.svg" alt="CRNN Handwriting Recognition — PyTorch CRNN + CTC with a Flask portal" width="100%">
</div>

<p align="center">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-CRNN%20%2B%20CTC-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3.x-000000?style=for-the-badge&logo=flask&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Tests" src="https://img.shields.io/badge/tests-44%20pytest-10b981?style=for-the-badge&logo=pytest&logoColor=white">
</p>

<p align="center">
  <sub>PyTorch · CRNN · CTC decoding · Tesseract fallback · Flask · SQLite · Firebase · ReportLab</sub>
</p>

<p align="center">
  <b>From a photographed line of handwriting to searchable, exportable text.</b><br>
  <sub>A complete transcription portal: a convolutional-recurrent network trained with CTC loss, a multilingual Tesseract fallback, per-user history, PDF exports, an admin console and optional Firestore sync.</sub>
</p>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 📖 Contents

- [How recognition works](#-how-recognition-works)
- [Features](#-features)
- [Model](#-model)
- [Quick start](#-quick-start)
- [Multilingual setup](#-multilingual-setup)
- [Accounts and auth](#-accounts-and-auth)
- [Firebase sync](#-firebase-sync)
- [Configuration](#-configuration)
- [API reference](#-api-reference)
- [Training and evaluation](#-training-and-evaluation)
- [Deployment](#-deployment)
- [Security](#-security)
- [Limitations](#-limitations)
- [License](#-license)

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔍 How recognition works

```mermaid
flowchart LR
    U[Upload image] --> V[Validate size, pixels, type]
    V --> P[Preprocess<br/>grayscale · normalise · resize]
    P --> M{Checkpoint loaded?}
    M -->|yes| C[CRNN forward pass]
    C --> D[CTC greedy decode]
    D --> T[Transcript + confidence]
    M -->|no| O[Tesseract fallback]
    O --> T
    T --> DB[(SQLite history)]
    T --> E[PDF / text export]
    DB -.optional.-> F[(Firestore)]
```

The portal always has a working path: if no PyTorch checkpoint is present, or the checkpoint fails to load, it delegates to Tesseract instead of failing the request.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ✨ Features

<table>
  <tr>
    <td valign="top" width="50%">

**Recognition**
- Line-level handwriting transcription
- CRNN + CTC with a trained checkpoint
- Multilingual Tesseract backend with per-request language selection
- Confidence scoring per result
- Automatic fallback when the model is unavailable

    </td>
    <td valign="top" width="50%">

**Portal**
- Drag-and-drop upload with client-side preview
- Result history with search and detail views
- Per-record image retrieval and PDF export
- Bulk results export
- Admin console for users, uploads and activity reports
- Dark, responsive UI with no build step

    </td>
  </tr>
  <tr>
    <td valign="top">

**Accounts**
- Local accounts with hashed passwords
- Session cookies with secure defaults
- Optional Google sign-in through Firebase
- Role separation between users and admins
- Profile avatars with upload limits

    </td>
    <td valign="top">

**Operations**
- SQLite persistence in WAL-friendly single-file form
- Optional SQLite → Firestore sync
- Startup restore from Firestore
- Keep-alive pinger for free-tier hosts
- Dockerfile and Render blueprint included

    </td>
  </tr>
</table>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🧠 Model

`src/model.py` implements a compact CRNN:

| Stage | Detail |
|:--|:--|
| Convolution | 7 conv layers, 64 → 512 channels, batch norm, ReLU |
| Pooling | Height reduction with width-preserving pools to keep sequence length |
| Sequence | 2-layer **bidirectional LSTM**, 256 hidden units |
| Head | Linear projection to the character set |
| Loss | CTC — no per-character alignment needed |
| Decoding | Greedy CTC collapse (blank removal + repeat merge) |

Training, checkpointing, dataset preparation and inference live in `train.py`, `src/dataset.py`, `src/checkpointing.py` and `src/inference_service.py`. Evaluation is a separate `evaluate.py` with character error rate reporting.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🚀 Quick start

Requires Python 3.11+.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env          # optional: auth, Firebase, limits
python app.py                 # http://127.0.0.1:5000
```

Or use the helper:

```bash
./run_portal.sh
```

<sub>`app.py` reads `PORT`, `OCR_DB_PATH`, `OCR_CHECKPOINT`, `FLASK_SECRET_KEY` and the `OCR_MAX_*` limits from the environment. Every limit has a working default.</sub>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🌐 Multilingual setup

Tesseract languages are optional; the app reports what is installed through `GET /api/ocr/capabilities`.

```bash
./scripts/install_tessdata_languages.sh
```

Set `OCR_TESSDATA_DIR` if your language files live outside the default path. The upload form accepts `ocr_languages` (`auto` by default), so a single deployment can serve multiple scripts.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔑 Accounts and auth

| Variable | Purpose |
|:--|:--|
| `ADMIN_USERNAME` | Bootstrap administrator username |
| `ADMIN_INITIAL_PASSWORD` | Bootstrap administrator password — set your own |
| `FLASK_SECRET_KEY` | Signs session cookies |
| `SESSION_COOKIE_SECURE` | Force `Secure` cookies behind HTTPS |

> [!WARNING]
> The seeded administrator exists only to get you in the first time. Set `ADMIN_INITIAL_PASSWORD` and `FLASK_SECRET_KEY` to real values, then change the password after the first login.

Google sign-in is optional. Without Firebase web credentials the username/password path still works.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔄 Firebase sync

Sync is off unless you turn it on.

| Variable | Purpose |
|:--|:--|
| `FIREBASE_DATA_SYNC_ENABLED` | Mirror SQLite tables to Firestore |
| `FIREBASE_RESTORE_ON_STARTUP` | Rebuild local state from Firestore on boot |
| `FIREBASE_SYNC_ON_STARTUP` | Run one sync pass at boot |
| `FIREBASE_SYNC_RETRY_SECONDS` | Retry interval for failed syncs |
| `FIREBASE_DATA_COLLECTION_PREFIX` | Namespace for written collections |
| `FIREBASE_SERVICE_ACCOUNT_JSON` / `_PATH` | Admin credentials (secret, never commit) |
| `FIREBASE_WEB_*` | Public web config for Google sign-in |

```bash
python -m src.firebase_sync --help
```

Sync is best-effort: a Firestore outage never blocks a transcription.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ⚙️ Configuration

All values are optional except the secret key in a real deployment.

| Group | Keys | Controls |
|:--|:--|:--|
| **Model** | `OCR_CHECKPOINT`, `OCR_DEVICE` | Weights path and CPU/CUDA selection |
| **Limits** | `OCR_MAX_FILE_BYTES`, `OCR_MAX_REQUEST_BYTES`, `OCR_MAX_FILES`, `OCR_MAX_IMAGE_PIXELS`, `OCR_MAX_TOTAL_PIXELS`, `OCR_MAX_DECODED_BYTES`, `OCR_MAX_AVATAR_PIXELS` | Decompression-bomb and upload guards |
| **Concurrency** | `OCR_MAX_CONCURRENCY` | Parallel inference bound |
| **Storage** | `OCR_DB_PATH`, `OCR_UPLOAD_DIR` | SQLite file and upload directory |
| **Languages** | `OCR_TESSDATA_DIR` | Tesseract language data |
| **Keep-alive** | `KEEP_ALIVE_ENABLED`, `KEEP_ALIVE_URL`, `KEEP_ALIVE_INTERVAL_SECONDS`, `RENDER_EXTERNAL_URL` | Self-ping on free-tier hosts |

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔌 API reference

| Method | Path | Purpose |
|:--|:--|:--|
| `GET` | `/` | Upload and recognise |
| `POST` | `/api/predict` | Transcribe one or more images |
| `GET` | `/api/history` | Current user's records |
| `GET` | `/api/history/<id>` | One record |
| `GET` | `/api/history/<id>/image` | Original upload |
| `GET` | `/api/history/<id>/export/pdf` | Per-record PDF |
| `POST` | `/api/export/results/pdf` | Bulk PDF export |
| `GET` | `/api/ocr/capabilities` | Installed languages and backend |
| `GET` | `/api/me` | Session identity |
| `POST` | `/api/auth/login` | Password login |
| `POST` | `/api/auth/register` | Create account |
| `POST` | `/api/auth/firebase-login` | Google/Firebase exchange |
| `POST` | `/api/auth/logout` | End session |
| `POST` | `/api/profile/avatar` | Upload avatar |
| `GET` | `/api/admin/overview` | Admin metrics |
| `GET` | `/api/admin/users` | User list |
| `GET` | `/api/admin/uploads` | Upload log |
| `GET` | `/api/admin/activity-report` | Activity report |
| `POST` | `/api/admin/firebase-sync` | Trigger a sync pass |
| `GET` | `/api/health` | Liveness |

Admin routes require an administrator session; history routes are scoped to the signed-in user.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🏋️ Training and evaluation

```bash
# build a dataset from public + local + historical samples
python scripts/prepare_training_dataset.py
python scripts/generate_synthetic_dataset.py

# train and checkpoint
python train.py --help

# measure character error rate
python evaluate.py --checkpoint checkpoints/best.pt
```

`requirements.txt` pins the runtime stack; training additionally benefits from a CUDA device. Checkpoints are written outside version control and selected at runtime with `OCR_CHECKPOINT`.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ☁️ Deployment

```bash
docker build -t handwriting-portal .
docker run -p 5000:5000 --env-file .env handwriting-portal
```

`render.yaml` describes a Render web service; `firebase.json` and `firestore.rules` cover Firebase hosting/auth if you use it. On a free tier, enable the keep-alive pinger so the instance does not sleep mid-demo.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## 🔐 Security

- Password hashes only — no plaintext credentials in the database.
- Session cookies are `HttpOnly` and `SameSite=Lax`, with `Secure` controlled by `SESSION_COOKIE_SECURE`.
- Upload validation covers byte size, total request size, file count, pixel count and decoded byte size before inference.
- File names are sanitised and stored under a controlled upload directory.
- Admin routes are role-checked server-side, not in the template.
- Firebase service-account JSON is read from the environment or a git-ignored path.
- CSV and PDF exports escape user-controlled text.

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
</div>

## ⚠️ Limitations

- **Handwriting is hard.** Accuracy drops sharply on cursive, low-contrast scans and skewed phone photos. The confidence score is a guide, not a guarantee.
- **Line-level, not layout-aware.** Multi-column pages and tables are not reconstructed; crop to a line for the best result.
- **Tesseract fallback is print-oriented.** It keeps the portal usable without weights but performs poorly on cursive.
- **SQLite is single-node.** Fine for a department-scale portal; move to Postgres before horizontal scaling.
- **Firestore sync is one-directional by default.** Restore is explicit and startup-gated.
- **No built-in model versioning.** One checkpoint is active at a time via `OCR_CHECKPOINT`.

## 📄 License

MIT — see [LICENSE](./LICENSE).

Trained checkpoints and datasets are not part of this repository. Tesseract language data keeps its own upstream license.

<br>

<div align="center">
  <img src="./assets/divider.svg" alt="" width="100%">
  <sub>Train it, ship it, and keep the fallback.</sub>
</div>
