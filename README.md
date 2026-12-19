# Tab-to-Digital-Hand: data and parameters

Supporting data for the paper *Tab-to-Digital-Hand: Fretting-Hand Poses from Guitar Tablature without Motion Capture or Training* (Worrasuwatthanakul and Chophuk, STE 2027, Springer LNNS). Citation details will be added when the proceedings are online.

This repository holds the data behind the paper's numbers: the 14 excerpts, the annotator's fingers, the fingers chosen by each of six methods, the solver's parameters, summary tables, and per-frame numbers from the hand stage. It does **not** contain the solver or hand-fitting code, the tablature files, the MANO hand model, any video, or the item-level answers of the blind check, the phrase check and the video readings (only their summary tables).

## Contents

| Path | What it is |
|---|---|
| `data/excerpts.csv` | The 14 excerpts: song, guitar-track index (0-based), bars with scored notes, set (first version / added) and number of scored notes. |
| `data/fingerings_scored_1000.csv` | The 1,000 scored notes with the annotator's finger and the finger chosen by each of the six methods. |
| `data/fingerings_all_fretted_1247.csv` | All 1,247 notes of the 14 excerpts that the hand stage was run on (ties and open strings included), with each method's finger. No annotator column. |
| `parameters/solver_parameters_v16_9.csv` | The 36 cost, threshold and rule constants of the solver (columns `name`, `value`, `unit`, `kind`, `meaning`, `defined_in`). `kind` is geometry, hard rule, preference or numerical. All values are developer-chosen assumptions, not measured from a hand. |
| `results/tables/` | Summary tables behind the paper's figures and tables (see below). |
| `results/hand/` | Hand-stage numbers: `system_frames.csv` (one row per keyframe and method), `hand_transitions.csv` (one row per transition between consecutive keyframes: `gap_s`, `wrist_mm`, `wrist_rot_deg`, `finger_max_deg`, `finger_mean_deg`) and `system_ik_summary.csv` (one row per excerpt and method). |

Tables in `results/tables/`:

| Files | What they hold |
|---|---|
| `table_fingers_*` | Agreement of each method's fingers with the annotator's: pooled exact and within-one-finger match with bar-level bootstrap intervals (`pooled`), differences from v16.9 (`paired_diff`), other bootstraps and drop-one-excerpt checks (`robustness`, `robustness_by_excerpt`), results by excerpt and by technique, first six vs. eight added excerpts (`old_vs_new`), fixed-finger and random baselines (`baseline`), finger usage, direction of disagreements and confusion counts. |
| `table_blind_*` | Blind check of the 229 notes where v16.9 and the annotator disagree (228 answered). |
| `table_phrase_*` | Whole-phrase playability check (41 phrases). |
| `table_youtube_*` | Comparison with fingers read from other players' videos (11 clips, 605 notes). |
| `table_hand_*` | Hand stage: mesh overlap and reach (`mesh_reach`), fingertip error, smoothness, joint ranges and v16.9 by excerpt. |
| `table_method_summary.csv` | One row per method with the main numbers. |

## Columns of `fingerings_scored_1000.csv`

`excerpt_id`, `excerpt`, `song` (artist), `note_idx` (order within the excerpt), `bar`, `string` (1 = highest-pitched string), `fret`, `technique` (empty, `H/P`, `bend`, `vib`, `slide` or a combination), `is_tie`, `to_finger`, `scored`, `annotator_finger`, then one column per method.

`is_tie` = 1 marks a tied continuation of the previous note, and `to_finger` = 1 means the note needs a finger (not a tie, not an open string). Only scored notes are in this file, so here `is_tie` is always 0 and `to_finger` and `scored` are always 1. The 247 notes of the 1,247-note file that are not scored are the 91 ties and open strings and 156 other notes that the annotator did not finger (mostly in the longer excerpts, which were fingered only in part, up to 100 notes).

Fingers are 1 = index, 2 = middle, 3 = ring, 4 = little finger. Methods:

| Column | Method |
|---|---|
| `v169` | Full solver (v16.9) |
| `v168` | v16.8, before the v16.9 changes |
| `norealism` | Window, little-finger, phrase and vibrato rules off |
| `notech` | Technique rules off |
| `b1` | Baseline B1: hand position at the lowest fret of the bar |
| `b2` | Baseline B2: stay in position |

## Checking the headline numbers

Exact match is the share of rows where a method's column equals `annotator_finger`; "within 1" allows a difference of one finger:

```python
import pandas as pd
d = pd.read_csv("data/fingerings_scored_1000.csv")
for m in ["v169", "v168", "norealism", "notech", "b1", "b2"]:
    exact = (d[m] == d["annotator_finger"]).mean()
    within1 = ((d[m] - d["annotator_finger"]).abs() <= 1).mean()
    print(m, round(100 * exact, 1), round(100 * within1, 1))
```

This prints:

```
v169 77.1 94.1
v168 76.1 94.2
norealism 64.8 90.2
notech 71.4 92.0
b1 57.7 85.2
b2 67.9 84.4
```

## Things to know

- There is one annotator, who is also an author and the developer, and the same person did the blind check, the phrase check and the video readings. The fingers are the annotator's own choice for each note, written before the solver was run on that excerpt. Agreement with one person is not a measure of correctness, as several fingerings can be playable.
- Bootstrap intervals in the tables resample bars (191 bars in the 14 excerpts), not notes.
- The hand-stage numbers are model-internal. `mesh_pen_mm` is the overlap between a rigid hand-skin mesh and a neck model, not a measurement of a real hand, and there is no motion-capture or real-hand reference.
- `system_ik_summary.csv` (`poor_frames`) and `system_frames.csv` (`poor`) contain a flag that marks a frame when the hand mesh overlapped the neck by more than 4 mm or the thumb was above the neck. It is not a measure of how natural a pose looks, and the paper does not report it. It is a different measure from the flagged-keyframe count of the first version of the paper (15 of 770 keyframes, which also counted failed solves and tilt), so the two counts should not be compared.
- Other columns of the hand-fitting stage (`rescued`, `reach_limit`, `abd_wide`, `tilt_deg`, `free_pass`, `err_active_mm`, `j00` and on) are given as produced. The joints `j00` and on are named in `results/tables/table_hand_joint_summary.csv`.
- Some tables were written with Thai labels. They are translated here to English; the numbers are unchanged.
- Tables of the comparison with fingers read from videos list no clip links, player names or footage.
- Tablature files are not included. Notes are identified by excerpt, bar, string and fret, which is enough to match them to the same tablature if you have it.

## License

The data, parameters and tables in this repository are released under the MIT License in `LICENSE`. The solver and hand-fitting code are not part of this release. The excerpts are short note sequences (bar, string, fret) from published songs, given only so that the paper's numbers can be checked; the rights to the music remain with their owners.
