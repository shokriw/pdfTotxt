# pdfTotxt

Extract text from a digital PDF with Python. Each page is written under a `--- Page N ---` marker.

Scanned pages produce no text. The script says so and stops. OCR packages are listed in `requirements.txt` for later work. This repository does not include an OCR script.

## Features

- Reads a text-based PDF with PyPDF2
- Writes one UTF-8 text file
- Marks page boundaries
- Stops with an install hint when the PDF has no text layer

## Tech stack

- Python 3
- PyPDF2 3.0.1

## Screenshot

<!-- Take this after a real run on a PDF you created. -->

![Terminal after a successful extraction](docs/extract-success.png)

## Installation

```bash
git clone https://github.com/shokriw/pdfTotxt.git
cd pdfTotxt
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate with `.venv\\Scripts\\activate`.

## Usage

Put a text-based PDF named `file.pdf` next to the script, then:

```bash
python simple_pdf_to_text.py
```

The text is written to `file.txt`.

## What this solves

Copying text out of a multi-page digital PDF by hand drops the page breaks. This script keeps one output file and a visible break between pages.

## What I learned

PyPDF2 returns an empty string for a scanned page. Treating that as success writes an empty file. The useful behavior is to stop and say that the file needs OCR.
