# MotifMiner

Find repeated melodic phrases across songs even when the starting pitch changes.

Use integer pitches and a phrase length of at least two. Hits use zero-based note offsets. Matching compares successive pitch differences and ignores timing.

## Run locally

From this folder with Python 3.8 or newer, run the included synthetic example and tests. Only the standard library is required.

```bash
python3 app.py
python3 -m unittest -v
```

Copy sample.json and edit its values, then run `python3 app.py your-input.json`.

## Sample output

```json
{
  "matches": [
    {
      "intervals": [
        2,
        3,
        -1
      ],
      "hits": [
        {
          "song": "dawn",
          "offset": 0
        },
        {
          "song": "dusk",
          "offset": 0
        }
      ]
    }
  ]
}
```

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["MotifMiner"]
    root --> n0["app.py: Application entrypoint"]
    root --> n1["sample.json: Structured JSON data / confi"]
    root --> n2["test_project.py: Automated test module"]
    root --> tests["Tests & Verification"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `MotifMiner` |
| **Status** | Active repository |
| **Files (tracked scope)** | 5 |
| **Primary Languages** | Python (2) |
| **Tests** | Included |
| **CI / Workflows** | Not configured |
| **License** | Not specified |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `.gitignore` | File | 1 | Git ignore rules |
| `app.py` | File | 1 | Application entrypoint |
| `README.md` | File | 1 | Project documentation |
| `sample.json` | File | 1 | Structured JSON data / config |
| `test_project.py` | File | 1 | Automated test module |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Run tests** | `python3 -m unittest discover -p 'test*.py'` |
