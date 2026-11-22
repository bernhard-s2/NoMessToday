# bit-field-docs

&#x1F1E9;&#x1F1EA;  **Deutsche Beschreibung:** [bit-field-docs auf bit-field.de](https://linux.bit-field.de/bit-field-docs.de.html)

**Find your documents – without changing the way you organize them.**

Your documents stay where they are. bit-field-docs helps you find them again.

bit-field-docs adds full-text search and automatic labeling to your existing document folders. It processes scanned images and PDF files, extracts text using OCR where necessary, and makes document contents searchable.

No new filing system, no prescribed workflow, and no cloud service required.

---

## Features

- Process existing JPG, PNG and PDF files.
- Scan documents directly using SANE-compatible scanners.
- OCR with Tesseract and OCRmyPDF.
- Extract existing PDF text without unnecessary OCR.
- Create searchable PDF files.
- Automatically assign labels based on configurable keywords.
- Add manual labels.
- Search document text and labels.
- Combine multiple search terms using AND logic.
- Store document metadata and extracted text in an SQLite database.
- Keep your existing directory structure.

## Installation

### Requirements

- Linux (tested with Ubuntu)
- Python 3
- SANE-compatible scanner (optional)

The installation script installs the required system packages and Python dependencies.

### Install

Download and run the installation script:

```bash
wget https://linux.bit-field.de/downloads/INSTALL.sh
chmod +x INSTALL.sh
./INSTALL.sh
```

The installer creates:

- Application directory: `~/bit-field-docs`
- Python virtual environment: `~/.venvs/bit-field-docs`

### Activate the Python environment

```bash
source ~/.venvs/bit-field-docs/bin/activate
```

## Usage

Change to the application directory:

```bash
cd ~/bit-field-docs
```

### Process a document

```bash
./scan_organizer.py file ~/scans/invoice.jpg \
    --label "Invoice" \
    --pdf_path "Invoices/2026/"
```

Supported formats:

- JPG / JPEG
- PNG
- PDF

Options:

- `--label`: Add comma-separated manual labels.
- `--pdf_path`: Specify a subdirectory for the resulting PDF.

For PDFs, existing text is extracted directly. If no usable text layer exists, OCR is performed.

### Scan a document

```bash
./scan_organizer.py scan \
    --device airscan:e0:Brother \
    --label "Contract" \
    --pdf_path "Contracts/"
```

Available scanner devices can be listed with:

```bash
scanimage -L
```

### Search documents

```bash
./scan_organizer.py search "invoice"
```

Multiple search terms are combined using AND logic. All terms must match the document text or its labels.

For further options, use:

```bash
./scan_organizer.py --help
./scan_organizer.py file --help
./scan_organizer.py search --help
```

## Working with your existing folders

bit-field-docs does not require you to move your documents into a new system or adopt a predefined filing structure.

You decide where your documents are stored and how your folders are organized.

By default, processed documents and the database are stored in:

```text
~/scans/                 # Scanner input
~/dokumente/             # Processed documents
    ├── Invoices/
    ├── Contracts/
    └── documents.db     # SQLite database
```

The folder structure can be adapted to your own requirements.

## Configuration

Application settings are defined in:

```text
config/settings.py
```

Keyword-based automatic labeling can be customized using the configuration files in:

```text
config/
```

## What's next?

We are currently working on an integration with the Caja file manager.

The goal is to make common tasks available directly from the file manager's context menu – for example, searching a database or indexing a directory.

## Troubleshooting

### Tesseract not found

Check the installation:

```bash
which tesseract
tesseract --list-langs
```

The German and English language data should be installed.

### PDF processing problems

Check the availability of the PDF tools:

```bash
ocrmypdf --version
pdftotext -v
```

### Scanner not detected

Check available scanners:

```bash
scanimage -L
```

Make sure the scanner is switched on and connected. Depending on the device, additional manufacturer drivers may be required.

### Python dependency problems

Activate the virtual environment and check dependencies:

```bash
source ~/.venvs/bit-field-docs/bin/activate
pip check
```

---

**bit-field-docs**  
A software project by bit-field  
https://bit-field.de

