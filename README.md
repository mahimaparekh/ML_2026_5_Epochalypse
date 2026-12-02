# Improve existing online trackers by measuring feature evolution of objects using Classical Machine Learning models

**ML 2026 – 5: Epochalypse** · CSE 623 (Machine Learning) · Ahmedabad University · M.Tech CSE (2025–2027). Author: Aagam Sheth (AU2544006).

## Overview

This project improves existing online multi-object trackers by measuring the **feature evolution of objects** over time using classical machine-learning models, evaluated on UAV (VisDrone) videos. Instead of relying solely on appearance/ReID deep networks, we extract hand-crafted + classical ML features from tracklets and use them to re-identify and associate objects across frames, reducing ID switches.

## What's included

- `results/reports/` — mid-semester and end-semester reports and presentations.
- `results/metrics/` — evaluation metrics (HOTA, MOTA, IDF1, ID switches, etc.) from tracking experiments.
- `README.md`, `.gitignore`.

Code, model weights, datasets, and large video files are intentionally excluded.

## Results (high level)

Tracking metrics are reported per sequence and overall (HOTA, DetA, AssA, MOTA, IDF1, ID switches, MT/PT/ML, Fragments) in `results/metrics/`. The end-semester report contains the full analysis and comparisons.

## Demo videos (`results/videos/`)

A few representative clips from the experiments:

- `tracking_demo_run2.mp4`, `tracking_demo_run137.mp4` — end-to-end tracking demos.
- `tracking_output_uav0000305.mp4` — per-sequence tracking output.

The full set of UAV sequence videos is large and kept locally.

## Reports

- `results/reports/mid_sem/` — mid-semester report + presentation.
- `results/reports/end_sem/` — end-semester report + presentation.
- `results/reports/weekly/` — weekly progress reports.

## Running (conceptual)

The experiments build on the VisDrone MOT dataset and a classical-ML feature-evolution pipeline. Dataset and weights are not distributed here; refer to the reports for methodology and reproduction details.

## License

See `LICENSE` (inherited from the original project). Code released for academic/research use. VisDrone data is governed by its own license.

## Contributors

<!-- readme: collaborators,contributors -start -->
<table>
	<tbody>
		<tr>
            <td align="center">
                <a href="https://github.com/mahimaparekh">
                    <img src="https://avatars.githubusercontent.com/u/68003035?v=4" width="100;" alt="mahimaparekh"/>
                    <br />
                    <sub><b>mahimaparekh</b></sub>
                </a>
            </td>
            <td align="center">
                <a href="https://github.com/Aagam41">
                    <img src="https://avatars.githubusercontent.com/u/58718250?v=4" width="100;" alt="Aagam41"/>
                    <br />
                    <sub><b>Aagam41</b></sub>
                </a>
            </td>
		</tr>
	<tbody>
</table>
<!-- readme: collaborators,contributors -end -->
