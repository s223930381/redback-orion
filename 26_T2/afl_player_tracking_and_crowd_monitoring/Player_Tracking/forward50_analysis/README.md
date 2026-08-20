# Forward-50 Player Location and Occupancy Analysis

This standalone prototype converts player detections from behind-goal football footage into structured positional information. It uses YOLO for person detection, BoT-SORT for persistent tracking IDs, the bottom-centre of each bounding box as an estimated ground location, and OpenCV point-in-polygon testing for Forward-50 and zone classification.

## Outputs

- `annotated_forward50.mp4`: tracking boxes, IDs, ground points and zones.
- `player_positions.csv`: one row per tracked detection.
- `zone_occupancy.csv`: player counts per zone for every processed frame.
- `run_summary.json`: run metadata, assignment coverage and limitations.

## Setup

Use Python 3.10-3.12 in a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config.example.json config.json
```

The example configuration limits processing to the first six seconds because the supplied Joondalup footage pans after the opening passage. This is an honest prototype constraint: fixed image polygons should only be used while the camera view is stable.

## Calibrate the footage

Copy the example configuration, then launch the calibration window:

```bash
cp config.example.json config.json
python calibrate_zones.py --video input/joondalup.mp4 --config config.json --time 0
```

For each requested shape, click at least three points clockwise around its boundary. Press **Enter** to save that polygon, **U** to undo the last point or **Escape** to cancel. Calibrate the outer Forward-50 region first, followed by the five non-overlapping zones. The program stores normalized coordinates and calibration metadata in `config.json`.

## Run

```bash
python forward50_tracker.py --video input/short_clip.mp4 --config config.json --output output
```

The first run may download the selected pretrained YOLO weights.

## Test

```bash
python -m unittest discover -s tests -v
```

The automated tests verify bottom-centre calculation, polygon scaling, boundary handling and zone assignment. Visual verification is still required because the field polygons depend on the camera view.

## Validation method

1. Select sample frames containing players in central and boundary positions.
2. Confirm each drawn ground point appears at the player's feet.
3. Compare the annotated zone label with the matching CSV row.
4. Inspect players close to the Forward-50 and internal zone boundaries.
5. Record incorrect inclusions, exclusions, zone labels and tracking-ID changes.

## Important limitations

- The output contains image coordinates rather than exact real-world field coordinates.
- Fixed polygons become inaccurate when the camera pans, tilts or zooms.
- Occlusion and missed detections can cause tracking-ID changes.
- The pretrained person detector may detect officials or spectators unless further filtering is added.
