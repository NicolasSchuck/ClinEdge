# OpenMed

OpenMed is a local-first Python SDK for working with clinical text. It helps
developers extract medical information, detect personally identifiable
information (PII), and de-identify clinical notes on hardware they control.

## What problem does it solve?

Clinical text is often unstructured and can contain sensitive patient data.
OpenMed provides one toolkit to:

- Extract entities such as diseases, medications, and anatomy.
- Detect and remove or replace PII in clinical text.
- Process data locally after the required model files are downloaded.
- Use the same capabilities from Python or a REST API.

OpenMed is a development tool, not a medical device. Using it does not by
itself make a system HIPAA-compliant; validate privacy and clinical behavior
for your own use case.

## Set up

OpenMed requires Python 3.10 or newer.

Install the package with the Hugging Face model runtime:

```bash
pip install --upgrade "openmed[hf]"
```

To develop from source:

```bash
git clone https://github.com/maziyarpanahi/openmed.git
cd openmed
uv pip install -e ".[dev,hf]"
```

Models are downloaded the first time they are used. After that, supported
workflows can run locally by loading model files from your machine.

## Run

Create a file named `example.py`:

```python
from openmed import analyze_text

result = analyze_text(
    "Patient started on imatinib for chronic myeloid leukemia.",
    model_name="disease_detection_superclinical",
)

for entity in result.entities:
    print(entity.label, entity.text, entity.confidence)
```

Run it:

```bash
python example.py
```

To run OpenMed as a local REST API, install the service dependencies and start
the server:

```bash
pip install --upgrade "openmed[hf,service]"
uvicorn openmed.service.app:app --host 127.0.0.1 --port 8080
```

The API is then available at `http://127.0.0.1:8080`.
