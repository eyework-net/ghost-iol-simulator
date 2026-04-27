# Ghost IOL Simulator v1

A browser-based visual matching tool for simulating postoperative ghosting after intraocular lens (IOL) implantation.

## Overview

Ghost IOL Simulator v1 is a simple web-based tool designed to help reproduce a patient's perceived ghosting phenomenon after IOL implantation. The interface allows the examiner or patient to adjust ghost distance, direction, opacity, blur, and lighting mode until the displayed image resembles the patient's subjective visual experience as closely as possible.

This tool is intended for:

* clinical communication
* exploratory research
* prototype development for postoperative visual quality assessment

## Features

* Adjustable target character
* Ghost distance control
* Ghost direction control
* Ghost opacity control
* Blur control
* Day / Night mode
* Patient ID input
* Eye selection
* CSV row generation for simple data export

## Use Cases

### Clinical use

The patient adjusts the parameters to reproduce their perceived ghost image after surgery.

### Research use

The generated parameters may be compared across IOL types, optical designs, or postoperative symptom groups.

Examples of candidate outcome measures:

* ghost distance
* ghost opacity
* directionality
* blur level
* day/night difference

## How to Use

1. Open the HTML file in a web browser.
2. Ask the patient to look at the displayed target.
3. Adjust the sliders until the image matches the patient's symptom as closely as possible.
4. Enter patient ID and eye information.
5. Click **Generate CSV Row**.
6. Copy and save the generated data.

## File Structure

Recommended repository structure:

```text
Ghost-IOL-Simulator/
├─ index.html
├─ README.md
└─ LICENSE
```

## GitHub Pages

This project can be published easily with GitHub Pages.

### Recommended setup

* Repository name: `ghost-iol-simulator`
* Main file name: `index.html`

### Publish steps

1. Upload `index.html` to the repository root.
2. Add this README.
3. Go to **Settings** → **Pages**.
4. Under **Build and deployment**, choose:

   * **Source**: Deploy from a branch
   * **Branch**: `main`
   * **Folder**: `/ (root)`
5. Save.
6. After deployment, the page will be available at:

```text
https://YOUR-USERNAME.github.io/ghost-iol-simulator/
```

## Notes

This version is a prototype and is not yet a validated psychophysical instrument. Reproducibility, calibration, display dependency, and test-retest reliability should be examined before formal clinical research use.

## Future Development

Potential future versions may include:

* screenshot export
* finer keyboard control
* sentence-based targets
* test-retest mode
* staircase-based psychophysical adjustment
* integrated halo / glare / starburst simulation

## License

Choose a license depending on your publication and distribution policy.
A permissive license such as MIT is suitable if you want broad reuse.

## Author

Developed for exploratory assessment of postoperative ghosting after IOL implantation.
