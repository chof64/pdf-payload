# pdf-payload

Proof of concept: inject a PDF JavaScript payload to show an alert.

## Requirements

- Python 3.14+
- pypdf

Install:

    pip install pypdf

## Usage

    python inject_pdf_payload.py input.pdf output.pdf

Optional message:

    python inject_pdf_payload.py input.pdf output.pdf --text "This is a safe POC alert."

## Behavior

- Output PDF: copied from input and saved to output path.
- PDF JavaScript payload: on open it creates an embedded PDF object named `poc.txt` containing your text.
- `app.alert()` communicates status and export attempts; some viewers block file writes by design.

## Notes

- This script is educational and demonstrates how PDF JavaScript injection works.
- The payload only calls `app.alert(...)` and does not alter local user files.


## Todo

- Payload on zip, encrypted zip.
