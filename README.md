<h1 align="center">SMartDoc-Vision</h1>

<p align="center">A document scanner that turns phone photos of pages into clean, scan-like images and PDFs.</p>

---

[Quick start](#quick-start) · [What is inside](#what-is-inside) · [Project layout](#project-layout) · [License](#license)

---

SmartDoc Vision is for students who photograph handwritten notes, assignments,
and printed pages with a phone. It finds the page, straightens it, and cleans
it up so the result is easier to read, store, share, or submit. It uses
classical computer vision with OpenCV, so it runs on an ordinary laptop.

## Quick start

From the repository root, install the dependencies and scan the sample pages:

```bash
pip install -r requirements.txt
python app.py --input assets/sample_inputs --output outputs --debug --make-pdf
# Browser version instead: streamlit run streamlit_app.py
```

For a single photo, pass that image file to `--input` instead of a folder.
`--debug` saves the step-by-step images, and `--make-pdf` combines the scanned
pages into one PDF in the output folder.

## What is inside

- [app.py](app.py): the command-line program. It takes one image or a folder
  of images and writes the scanned results to the output folder.
- [streamlit_app.py](streamlit_app.py): an optional browser version for
  uploading an image and downloading the scanned result.
- [src/document_scanner.py](src/document_scanner.py): the scanning steps —
  grayscale conversion, blurring, edge and contour detection, finding the
  four page corners, perspective correction, and cleaning up the page.
- [src/pdf_utils.py](src/pdf_utils.py): combines scanned pages into one PDF.
- [assets/sample_inputs](assets/sample_inputs): sample photos to try, with
  examples of the expected scans in
  [assets/sample_outputs](assets/sample_outputs).
- [report/project_report.md](report/project_report.md): the written project
  report, also available as `report/project_report.docx`.

The scanner works best when the whole page is visible, the background
contrasts with the paper, and the photo is not very blurry. It does not handle
non-rectangular documents.

## Project layout

```
SMartDoc-Vision/
├── app.py              # command-line scanner
├── streamlit_app.py    # browser version
├── requirements.txt    # Python dependencies
├── src/                # scanning and PDF code
├── assets/             # sample inputs and outputs
├── scripts/            # sample-image generator
└── report/             # project report
```

## License

This project is under the MIT License, as stated in [LICENSE](LICENSE).
