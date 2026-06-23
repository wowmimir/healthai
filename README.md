# How to setup the repository

## Installation

- Clone the repository

- initialize a new virtual environment using ```uv init``` followed by ```uv venv```

- activate the venv using ```.venv\Scripts\activate```

- execute ```uv add -r requirements.txt``` to install all dependencies 

- **important note : install torch enabled docling to activate GPU use during docling use otherwise CPU execution slows down overall execution significantly**

- install ollama and serve ollama using ``` ollama serve ```

- pull the gemma4:31b-cloud & minimax-m3:cloud models using ```ollama pull gemma4:31b-cloud``` and ```ollama pull minimax-m3:cloud``` respectively

## How to setup Google Cloud Translation

- The translation services use a mixutre of Ollama + transliteration using the Google Cloud Translation API
- Go to https://console.cloud.google.com and create a new project
- Go to **IAM & Admin** and create a new service account
- Create the new account and go to Keys and create a new key
- Choose json and store the saved as **healthai-key.json** file under **keys/** directory (naming should be exact)

## Font for Bengali Translation

- Go to https://fonts.google.com and download the Noto Sans Bengali Library
- save the **NotoSansBengali-Regular.ttf** under **fonts/** directory (naming should be exact)

## Playwright for PDFs

- This project uses playwright with chromium for local high quality pdf generation 

- run ```uv add playwright``` followed by ```uv run playwright install chromium``` to set it up

# How to use the respository

## AI Prescription Summary generation

### Workflow

- the sample health report pdf is under **data/peerless.pdf**
- execute the following to start the summarization engine
    ```python
    uv run generation/prescription.py 
    ```

- json schema and markdown saved under **outputs\prescription.json** & **outputs\prescription.md**

- once the json is generated you can run ```uv run pdf/pdfpresc.py``` to generate the english pdf for the prescription -> saved under **outputs/prescription.pdf**

### Libraries and Tools Used
* `typing.TypedDict`, `List`, and `Dict`: Standard Python typing tools utilized to define explicit dictionary shapes and structural types.
* `fitz` (PyMuPDF): A third-party library responsible for extracting text from the input PDF file.
* `pydantic` (`BaseModel`, `Field`): A data validation library used to outline schema definitions (`Medication`, `PrescriptionData`) for structured medical data.
* `langgraph.graph` (`StateGraph`, `END`): A framework used to orchestrate the application's processing flow as a linear state machine.
* `langchain_ollama` (`ChatOllama`): An LLM interface module used to route system prompts and raw text to a locally/cloud-hosted `gemma4:31b-cloud` model.


## How It Works (Core Logic)
* **Workflow Orchestration**: It sets up a linear three-step pipeline using LangGraph, passing an explicit state object (`PrescriptionState`) between connected steps.
* **Node 1 (Text Extraction)**: It opens the target PDF file using PyMuPDF, loops through its pages to pull raw text strings, and runs a cleaning function to remove known garbage patterns (like "Image not found").
* **Node 2 (Structured Parsing)**: It passes the cleaned text alongside a strict system instruction prompt to the `gemma4` language model, expecting a highly specific JSON response. It manually strips away any trailing markdown code fences (````json`) and parses the string back into a Python dictionary.
* **Node 3 (Markdown Generation)**: It iterates through the structured keys (patient, doctor, medications, vitals, etc.) and constructs a cleanly formatted, patient-friendly Markdown document complete with a markdown table for the medicine schedules.
* **File Export**: Once the graph execution completes successfully, it writes out two individual files inside an `outputs/` folder: `prescription.json` and `prescription.md`.


### Expected output
* **`outputs/prescription.json`**: A file containing valid JSON that adheres to the defined medical schema (fields covering patient demographics, vital statistics, exact medication rules, dietary advice, and doctor registration details).
* **`outputs/prescription.md`**: A clean, patient-facing markdown file titled "📋 Patient Care Plan & Medication Guide" that translates the raw medical data into readable list segments and an active Markdown table for scheduled daily treatments.

## AI Bengali Prescription generation

### Workflow

- once the json is generated from the initial prescription ai summary generation you can run ```uv run translation/transpresc.py``` to generate the bengali md file for the prescription which is saved under **outputs/prescription_translated.md**

- the further convert the md to a pdf run ```uv run pdfbengali/pdfpresc.py``` -> saved under **outputs/prescription_translated.pdf**

### Libraries and Tools Used
* `google.cloud.translate_v2 (translate)`: Third-party translation library used to connect to Google Translate services.

* **Ollama (`gemma4:31b-cloud`)**: A local artificial intelligence framework configured to refine structured metrics into patient-friendly Bengali summaries.



---

### How It Works (Core Logic)

* **Configuration Setup**: The script defines baseline system environment metrics pointing directly to input medical files (`outputs/prescription.json`), translation markdown outcomes (`outputs/prescription_translated.md`), Google service credentials, and specific local Ollama port addresses.


* **Direct Static Translations**: The engine processes predictable foundational medical vectors using hardcoded translation dictionaries (`SEX_MAP`, `FOOD_RELATION_MAP`, and `DOSAGE_MAP`) to instantly resolve standard medication frequencies and ingestion relationships.


* **Algorithmic Text Localization**: Dynamic descriptive metrics (like food advice, specialized tests, and medical diagnoses) are passed to a `translate_text` helper function which triggers raw English-to-Bengali conversions using the authenticated Google Translate client.


* **LLM Summary Customization**: For the initial overview component, the system utilizes a targeted prompt block to direct Ollama to craft a condensed summary paragraph using simple Bengali while mandating the structural preservation of medicine names, exact counts, and timelines.


* **Numerical Safety Validation Check**: To ensure critical dosing limits are never omitted during translation:
* The script uses a multi-character mapping dictionary (`str.maketrans`) to normalize Bengali digits (`০-৯`) into English baseline characters (`0-9`).


* It extracts numbers from both the baseline source string and final output file via regex matching patterns (`extract_numbers`).


* It conducts a validation run (`validate_numbers`), flagging console warnings if any dosage value or numerical metric is missing.




* **Markdown Assembly File Compilation**: All compiled pieces—spanning structural headers, general summaries, medicine scheduling tables, food rules, test itineraries, follow-up timelines, diagnosis lines, and formal clinical warnings—are written to disk as a complete, styled markdown report.



---

### Expected Output

* **Terminal Console Indicators**: The console prints out live operational process trackers including file validation alerts, data parsing confirmations, and numerical integrity flags showcasing missing elements if safety thresholds fail.


* **Formatted Markdown Layout**: A localized patient document (`outputs/prescription_translated.md`) mapped out through distinct structural blocks:
* **Header**: Patient care system welcome message stating compliance guidelines.


* **Actionable Overview Paragraph**: An AI-generated, simplified patient brief safely rendering drug specifications.


* **Medication Schedule Table**: A 4-column structured table detailing localized dosage frequencies, food timings, and translated duration counts.


* **Dietary & Test Guidelines**: Bulleted lists tracking localized clinical rules alongside explicit english test titles.


* **Follow-up Date Block & Health Assessment Summary**: Distinct monitoring segments detailing subsequent clinical sessions and primary diagnoses.


* **Disclaimer Notice**: A bold closing statement reminding patients to seek professional validation before altering any medication schedules.


## AI Health Report Summary generation

### Workflow

- the sample health report pdf is under **data/reportnew.pdf**
- execute the following to start the summarization engine
    ```python
    uv run generation/report.py 
    ```

- json schema and markdown saved under **outputs\report.json** & **outputs\report.md**

- once the json is generated you can run ```uv run pdf/pdfreport.py``` to generate the english pdf for the report -> saved under **outputs/report.pdf**

### Libraries and Tools Used

* **`typing (TypedDict)`**: Used for static type-hinting of the LangGraph state (`PipelineState`).
* **`docling (DocumentConverter)`**: Used to convert the input PDF file into clean Markdown format.
* **`langgraph (StateGraph, END, START)`**: Used to build and orchestrate a linear state machine (graph) to process the health report sequentially.
* **`pypdf (PdfReader, PdfWriter)`**: Used to isolate and extract a specific range of pages (`PAGE_START` to `PAGE_END`) from the source PDF before document conversion.

---

## How It Works (Core Logic)

The service functions as a data extraction and summarization pipeline for structured medical lab PDF. It organizes its steps into a sequential LangGraph workflows as follows:

1. **Extraction**: Trims the source PDF down to pages 1–10 and passes it to `docling` to turn the layout into raw Markdown.
2. **Cleaning**: Uses regular expressions to strip out repetitive patient headers, page numbers, trailing spaces, false artifacts, and unwanted formatting noise.
3. **Section Splitting**: Locates anchor headings (such as `## Quick Health Summary` and `## Health Advisory`) to isolate specific blocks of text for modular parsing.
4. **Metadata & Score Parsing**: Automatically extracts patient details (Name, Age, Gender, ID) and grabs the deterministic overall "Health Score" alongside its diagnostic counts (total parameters, borderline, out of range).
5. **Tabular Data Parsing**: Scans body systems and individual panel tables to break down test names, parsed numerical values, associated units, reference ranges, and flag statuses (`normal`, `borderline`, or `out_of_range`).
6. **Flagged Tests Calculation**: Automatically cross-references findings, calculates percentage deviations from normal bounds, ranks issues by severity, and surfaces anomalies.
7. **AI Summary Layer**: Feeds a strictly constrained prompt containing the top findings into a locally hosted LLM via Ollama (`minimax-m3:cloud`). The model produces an easily readable, jargon-free summary tailored for non-medical users.
8. **Validation**: Ensures structural integrity by verifying types, validating math consistency (e.g., do the individual sub-tests match the aggregate summary numbers?), and identifying parsing inconsistencies.

---

## Expected Output

Running this file generates two distinct files within an `outputs/` directory:

* **`report.json`**: A highly structured, nested JSON dataset following a strict schema that includes:
* `patient`: Nested dictionary of basic demographics.
* `health_score`: Score metric out of 100 alongside its mapped category text.
* `key_indicators`: Aggregated status integers.
* `system_summary`: Array of body systems with key result strings.
* `panels`: Granular itemized lists of every medical test captured, with parsed float values and reference ranges.
* `health_advisory`: Categorized health warnings and descriptions.
* `flagged_tests`: Severity-ranked list of anomalous tests paired with calculated deviation percentages.
* `ai_summary`: Simple patient-facing explanations split into `overall`, `critical_findings`, `positive_findings`, `recommendations`, and `health_score_explanation`.
* `metadata`: Contextual pipeline details including generation timestamps and internal parsing validation flags.


* **`report.md`**: A clean, fully formatted, and human-readable Markdown summary designed for patients. It organizes all the extracted data from the JSON file into neat Markdown tables, bulleted structural observations, highlighted blockquotes for key blurbs, and actionable recommendation sections.

## AI Bengali Report generation

### Workflow

- once the json is generated from the initial prescription ai summary generation you can run ```uv run translation/transreport.py``` to generate the bengali md file for the prescription which is saved under **outputs/report_translated.md**

- the further convert the md to a pdf run ```uv run pdfbengali/pdfreport.py``` -> saved under **outputs/report_translated.pdf**

### Libraries and Tools Used

* `google.cloud.translate_v2 (translate)`: Third-party client library used to interact with the Google Translate API for initial text translations.
* **Ollama (`gemma4:31b-cloud`)**: A local LLM engine used to refine the raw Google translations into natural, context-aware Bengali medical narrative.

---

### How It Works (Core Logic)

* **Initialization & Input Loading**: The script reads structured clinical profile data from a local JSON file (`outputs/report.json`) and attempts to authenticate the Google Translate client using a service account key file.
* **Dictionary-First Translation**: When processing medical elements (test titles, organ profiles, risk states, or UI blocks), it first references a comprehensive hardcoded static dictionary (`MEDICAL_TERMS`) to ensure exact, culturally accepted clinical terminology matches.
* **Hybrid Translation Pipeline**: For dynamic narrative chunks (like AI summaries or condition descriptions) where static mapping fails:
1. The text is sent to the **Google Translate API** for a baseline translation.
2. That baseline is then passed to a **local Ollama model** with a specific prompt instruction instructing it to rewrite the text into simplified, rural-patient-friendly Bengali prose while preserving medical accuracy, units, and metrics.


* **Contextual Digit Normalization**: The program distinguishes between tabular and narrative text to conform to a specific stylistic design:
* **Tables and Metrics**: Preserves standard English digits (`1, 2, 3...`) inside quantitative structures like summary count metrics, flagged lab tables, and clinical status grids.
* **Narrative Text**: Uses a regex-based helper function (`to_bengali_digits`) to convert English digits to Bengali native numbers (`১, ২, ৩...`) across explanations, recommendations, and prose descriptions.


* **Markdown Structuring & Output**: The script sequentially maps out standard health document blocks—including Patient Demographics, Health Score indicators, Flagged Test tables, System-by-System summaries, Health Advisories, and an AI-generated assessment—saving everything into a finalized markdown file (`outputs/report_translated.md`).

---

### Expected Output

* **Structured Markdown File**: A cleanly structured Markdown document (`outputs/report_translated.md`) localized entirely in Bengali featuring:
* Header blocks detailing patient metadata (Name, Age, ID).
* An highlighted block containing the localized health score alongside translated contextual summaries.
* A Markdown table showcasing up to 10 out-of-range clinical metrics with English digit counts but Bengali test names and warnings.
* An organ system diagnostic overview status grid.
* Granular localized medical advice blocks broken down by body system.
* A formal concluding footnote detailing an AI disclaimer advising consultation with a licensed clinical professional.