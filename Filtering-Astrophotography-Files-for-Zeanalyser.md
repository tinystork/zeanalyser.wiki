
## Context and Objective

Zeanalyser is a platform dedicated to the automated analysis and processing of astrophotography images. *Stacking* (combining multiple exposures) enhances the signal-to-noise ratio and reveals faint details. To ensure the highest quality results, it is essential to pre-filter images based on relevant metadata criteria.

## Why Filter?

* **Data Consistency**: Avoid mixing frames captured under vastly different conditions.
* **Calibration Accuracy**: Match flats, darks, and bias frames to the characteristics of the image set.
* **Processing Efficiency**: Reduce artifacts and optimize Zeanalyser’s performance.

## Filtering by Light Pollution Level (Bortle)

### 3.1. Definition of the Bortle Scale

The Bortle Scale categorizes sky quality into nine levels (1 = darkest sky, 9 = heavily light-polluted urban sky). It indicates the visibility of deep-sky objects and the brightness of the sky background.

### 3.2. Benefits of Bortle-Based Filtering

* **Uniform Sky Background**: Ensures a consistent noise floor across frames.
* **Artifact Reduction**: Simplifies photometric corrections.
* **Exposure Optimization**: Select exposure durations suited to the measured light pollution.

### 3.3. Implementation in Zeanalyser

1. **FITS Headers**: Include a `BORTLE` keyword via EXIF-to-FITS scripts.
2. **Session Filters**: Configure a filter on the `BORTLE` metadata field in the Zeanalyser interface.
3. **Quality Reports**: Generate a summary of frame counts per Bortle level before stacking.

## Filtering by Optical Filter Type

### 4.1. Common Filter Types

* **LRGB**: Luminance, Red, Green, Blue filters.
* **Narrowband**: Hα, O III, S II, etc., isolating specific emission lines.

### 4.2. Benefits of Filter-Based Sorting

* **Spectral Consistency**: Stack each channel separately.
* **Tailored Calibration**: Apply appropriate flats and darks for each filter.
* **Artifact Control**: Prevent mixing incompatible signals.

### 4.3. Implementation in Zeanalyser

1. **Naming Convention**: Suffix filenames (e.g., `_Ha`, `_OIII`, `_R`, `_G`, `_B`).
2. **Automatic Rules**: Define project profiles with rules for each filter type.
3. **Filter Statistics**: Display frame counts and average quality metrics (FWHM, score).

## Filtering by Capture Location

### 5.1. Site Impact

* **Seeing Conditions**: Atmospheric stability.
* **Local Light Pollution**: Nearby city lights or industrial sources.
* **Horizon Obstructions**: Trees, buildings, terrain.

### 5.2. Benefits of Site-Based Filtering

* **Homogeneous Conditions**: Similar seeing and transparency.
* **Local Calibration Frames**: Flats and darks created on-site.
* **Reduced Flexure**: Consistent equipment setup.

### 5.3. Implementation in Zeanalyser

1. **Site Folders**: Organize imports by location.
2. **GPS Metadata**: Extract coordinates from FITS headers.
3. **Location Filter**: Use the `SITE` field to group and analyze frames.

## Integration into Zeanalyser

* **Session Profiles**: Preconfigure rule sets for Bortle, filter type, and site.
* **Command-Line Interface**: Automate filtering steps before running the stacking pipeline.
* **Reporting**: Produce detailed PDF/HTML summaries of the filtering process and data quality.

## Conclusion

Filtering by light pollution level, optical filter type, and capture location is a critical first step in the Zeanalyser workflow. It ensures data consistency, simplifies calibration, and maximizes the final astrophotography image quality.