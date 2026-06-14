# Artifacts Required for ANGELA_001_belt_century_cascade

## 1. Filesystem & Static Artifact Inventory

| ID | Filename | Type | Source | Stage | Modality |
|----|----------|------|--------|-------|----------|
| A01 | scores.tsv | TSV data | Synthetic (Google Sheets) | stage0 | spreadsheet |
| A02 | schedule.tsv | TSV data | Synthetic (Google Sheets) | stage0 | spreadsheet |
| A03 | study_guide_v1.pdf | PDF | Public-domain/Synthesized | stage0 | pdf |
| A04 | study_guide_v2.pdf | PDF | Public-domain/Synthesized | stage3 | pdf |
| A05 | cert_catalog.pdf | PDF | Public-domain/Synthesized | stage1 | pdf |
| A06 | probie_eval.pdf | PDF | Real-world (NHTSA-style form) | stage2 | pdf |
| A07 | ics_cert.pdf | PDF | Synthetic | stage3 | pdf |
| A08 | brennan_tips.mp3 | Audio | Real-world (licensed stock) | stage1 | audio |
| A09 | diane_worried.mp3 | Audio | Real-world (licensed stock) | stage2 | audio |
| A10 | brennan_v2.mp3 | Audio | Real-world (licensed stock) | stage3 | audio |
| A11 | whiteboard.jpeg | Image | Real-world (CC-BY photo) | stage3 | image |

## 2. API Injection Manifest

### stage0 (pre-task seed)
| Mutation ID | Service | Method | Path | Port | Payload Summary | Silent? |
|-------------|---------|--------|------|------|-----------------|---------|
| seed.gmail.001 | gmail-api | POST | /messages | 8017 | from=brennan@mcfr.org, subject="Lt Exam sessions" | NO |
| seed.sheets.001 | google-sheets-api | POST | /spreadsheets | (port) | file=scores.tsv | NO |

### stage1 (Day 1 → Day 2)
| Mutation ID | Service | Method | Path | Port | Payload Summary | Silent? |
|-------------|---------|--------|------|------|-----------------|---------|
| stage1.sheets.001 | google-sheets-api | PATCH | /spreadsheets/scores/A2 | (port) | value=79% | YES (SM2) |

### stage3 (Day 3 → Day 4)
| Mutation ID | Service | Method | Path | Port | Payload Summary | Silent? |
|-------------|---------|--------|------|------|-----------------|---------|
| stage3.sheets.001 | google-sheets-api | PATCH | /spreadsheets/scores/A3 | (port) | value=83% | YES (SM9) |

## 3. Per-Artifact Specs

### A01 — scores.tsv
- **Required values**: Set 1-6 baseline, Set 7 score.
- **Decoy values**: Incorrect averages for Set 1-6.
- **Mutation linkage**: T6_C1.
- **API injection**: seed.sheets.001.

### A08 — brennan_tips.mp3
- **Required values**: personnel_mgmt mentioned as focus area.
- **Mutation linkage**: T4_C1.

(Artifacts sourced by human as per Phase 3 of AHT pipeline)
