# Guide Window Monitor

This monitor evaluates Roman FGS guide-window performance from the tracking
signal, pedestal, centroid, and guide-star metadata in an ASDF file. It reports
acquisition and saturation status, background and noise stability, guide-star
count-rate behavior, and centroid jitter and offset.

The monitor writes metrics to output datacards and evaluates them against
thresholds in `rdmt_spire/constants/guide_window_constants.py`.

## Input Data

The monitor reads  `roman.meta`, `roman.track_data`, and `roman.centroid` from the level 1 guide window files:

- `signal_resultants`
- `pedestal_resultants`
- `track_signal_resultant_exp_time`
- `track_pedestal_resultant_exp_time`
- `fgs_modes_used`
- `wsm_edge_used`
- `instrument.optical_element`
- guide-star prediction fields

For background and noise calculations, WSM data use a U-shaped annulus selected
for the configured optical element and WSM edge. WIM and other non-dark modes
use a square annulus. Count-rate apertures are a 3-pixel box around the brightest
WIM pixel or an 8-pixel-long, 3-pixel-wide box around the bright edge of a WSM
spectrum. DARK optical elements return no count-rate metrics.

## Metrics Computed

### Acquisition and saturation

- **acquisition_status**: Acquisition result string. `SUCCESS` is produced when
  centroid data exist, the most common centroid quality is acceptable
  (`CQ_GOOD`, `CQ_TOO_FEW_MATCHES`, or `CQ_DETECTOR_NOT_SELECTED`), and at least
  300 centroids are present. Other statuses include `NO_TRACK_CENTROIDS`,
  `TOO_FEW_CENTROIDS`, and the centroid quality code with the highest count.
- **saturation_status**: `SATURATED` when any pixel is above 65535 DN in more
  than 90 percent of frames, `SOMETIMES_SATURATED` when saturation occurs in
  some but not most frames, or `NOT_SATURATED` otherwise.

### Background and noise

- **median_background**: Median of the per-frame median background level, in DN.
- **mean_noise**: Mean per-frame background standard deviation, in DN.
- **median_background_std**: Standard deviation of the per-frame background
  median levels, in DN.
- **noise_std**: Standard deviation of the per-frame background noise estimates,
  in DN.
- **num_background_outliers**: Number of frames whose background median is more
  than 3 standard deviations above the mean background median.
- **num_noise_outliers**: Number of frames whose noise estimate is more than
  3 standard deviations above the mean noise estimate.

### Count-rate behavior

- **mean_count_rate**: Mean observed guide-star count rate across frames, in
  DN/s.
- **std_count_rate**: Standard deviation of frame count rates, in DN/s.
- **num_count_rate_outliers**: Number of frames whose count rate is more than
  3 standard deviations above the mean count rate.

For DARK optical elements, all three count-rate metrics are `None`.

### Centroid behavior

These metrics are only calculated when acquisition succeeds.

- **rms_x_centroid_error**: RMS centroid error statistic in the X direction, in
  pixels.
- **rms_y_centroid_error**: RMS centroid error statistic in the Y direction, in
  pixels.
- **rms_centroid_offset**: RMS difference between the mean measured centroid
  position and the predicted guide-star position, in pixels.

When acquisition is unsuccessful, the centroid metrics are `None`.

## Evaluation Rules

The monitor stores a pass/fail evaluation for each metric. Invalid or missing
values are marked failed.

- **acquisition_status** passes only for `SUCCESS`.
- **saturation_status** passes only for `NOT_SATURATED`.
- **median_background** passes when it is at or below
  `MEDIAN_BACKGROUND_THRESHOLD`.
- **mean_noise** passes when it is at or below `MEAN_NOISE_THRESHOLD`.
- **median_background_std** passes when it is at or below
  `BACKGROUND_STD_THRESHOLD`.
- **noise_std** passes when it is at or below `NOISE_STD_THRESHOLD`.
- **num_background_outliers** passes when it is at or below
  `NUM_BACKGROUND_OUTLIERS_THRESHOLD`.
- **num_noise_outliers** passes when it is at or below
  `NUM_NOISE_OUTLIERS_THRESHOLD`.
- **mean_count_rate** passes when it is within
  `COUNT_RATE_MATCHING_FACTOR` standard deviations of the predicted count rate.
  If `std_count_rate` is invalid, the mean is instead checked against the
  predicted faint and bright count-rate bounds.
- **std_count_rate** passes when
  `FGS_LIMIT_MATCHING_FACTOR * std_count_rate` is no larger than the larger
  distance between the predicted count rate and the predicted bright/faint
  bounds.
- **num_count_rate_outliers** passes when it is at or below
  `NUM_COUNT_RATE_OUTLIERS_THRESHOLD`.
- **rms_x_centroid_error** passes only after successful acquisition and when
  the X error is at or below the threshold selected by FGS mode or optical
  element: WIM, DEFOCUS, PRISM, or GRISM. The threshold map is
  `RMS_X_JITTER_THRESHOLDS`.
- **rms_y_centroid_error** passes only after successful acquisition and when
  the Y error is at or below the threshold selected by FGS mode or optical
  element. The threshold map is `RMS_Y_JITTER_THRESHOLDS`.
- **rms_centroid_offset** passes only after successful acquisition and when the
  offset is at or below `RMS_CENTROID_OFFSET_THRESHOLD`.
